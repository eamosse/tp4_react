# TP Jour 4 — Chirpy : 4 pages + auth

**Durée : 1 h 15** · **Prérequis : TP jour 3 terminé** · **Solution de référence : `solutions/jour-4/`**

## Objectif

Transformer Chirpy en vraie appli multi-pages avec authentification :

- 4 routes : `/feed`, `/login`, `/register`, `/profile/:username`,
- `<ProtectedRoute>` autour de `/feed` et `/profile/:username`,
- `<AuthProvider>` qui gère login/register/logout et le token JWT,
- header qui affiche `Logout` quand connecté, `Connexion` sinon,
- plus de `VITE_DEV_TOKEN` en dur — l'utilisateur se connecte vraiment.

## Dépendance

```bash
cd examples/chirpy/frontend
npm install react-router-dom
```

## Ce qu'on crée

```text
src/
├── context/
│   └── AuthContext.tsx        # AuthProvider + useAuth()
├── components/
│   └── ProtectedRoute.tsx     # garde
├── pages/
│   ├── FeedPage.tsx           # reprend la logique de App.tsx jour 3
│   ├── LoginPage.tsx
│   ├── RegisterPage.tsx
│   └── ProfilePage.tsx
└── App.tsx                    # devient un routeur
```

## Étape A — `AuthProvider` (≈ 20 min)

Dans `src/context/AuthContext.tsx` :

```tsx
import { createContext, useContext, useEffect, useReducer } from "react";
import { apiFetch } from "../api/client";
import type { PublicUser } from "../types/post";

type AuthState =
  | { status: "anon" }
  | { status: "authed"; user: PublicUser; token: string };

interface AuthValue {
  state: AuthState;
  login: (username: string, password: string) => Promise<void>;
  register: (u: string, p: string, displayName: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthValue | null>(null);

export function useAuth(): AuthValue {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside AuthProvider");
  return ctx;
}

export function AuthProvider({ children }: { children: React.ReactNode }) {
  // TODO : useReducer avec les actions login/logout
  // TODO : au mount, lire le token en localStorage et faire apiFetch("/auth/me")
  // TODO : exposer { state, login, register, logout }
}
```

Points d'attention :

- Au **mount**, si un token existe en localStorage, appelez `/auth/me` pour récupérer le user. Sinon, état `anon`.
- `login` / `register` → stockent le token, mettent à jour l'état.
- `logout` → supprime le token de localStorage, remet à `anon`.

## Étape B — le routeur dans `App.tsx`

```tsx
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import { AuthProvider } from "./context/AuthContext";
import ProtectedRoute from "./components/ProtectedRoute";
import Header from "./components/Header";
import FeedPage from "./pages/FeedPage";
import LoginPage from "./pages/LoginPage";
import RegisterPage from "./pages/RegisterPage";
import ProfilePage from "./pages/ProfilePage";

export default function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Header />
        <Routes>
          <Route path="/" element={<Navigate to="/feed" replace />} />
          <Route
            path="/feed"
            element={
              <ProtectedRoute>
                <FeedPage />
              </ProtectedRoute>
            }
          />
          <Route path="/login" element={<LoginPage />} />
          <Route path="/register" element={<RegisterPage />} />
          <Route
            path="/profile/:username"
            element={
              <ProtectedRoute>
                <ProfilePage />
              </ProtectedRoute>
            }
          />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}
```

## Étape C — `ProtectedRoute`

```tsx
import { Navigate, useLocation } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

export default function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { state } = useAuth();
  const location = useLocation();

  if (state.status !== "authed") {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  return <>{children}</>;
}
```

## Étape D — `LoginPage`

Formulaire simple (username + password), appelle `auth.login`, puis redirige vers l'URL d'origine ou `/feed`.

```tsx
const { login } = useAuth();
const navigate = useNavigate();
const location = useLocation();

async function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
  try {
    await login(username, password);
    const from = (location.state as { from?: Location } | null)?.from?.pathname ?? "/feed";
    navigate(from, { replace: true });
  } catch (err) {
    setError(err instanceof Error ? err.message : "Erreur");
  }
}
```

Ajoutez un `<Link to="/register">Créer un compte</Link>` sous le formulaire.

## Étape E — `RegisterPage`

Idem, mais avec 3 champs : `username`, `password`, `displayName`.
Après inscription, redirige vers `/feed`.

## Étape F — `ProfilePage`

```tsx
const { username } = useParams<{ username: string }>();
const { data: profile, isPending, error } = useQuery({
  queryKey: ["profile", username],
  queryFn: async () => {
    // TODO : besoin de l'ID du user. Option :
    //   1. ajouter GET /users?username=X côté backend (hors périmètre)
    //   2. lire l'ID depuis le seed mappé côté front
    //   3. simplifier : afficher juste @{username} et ses posts filtrés
    //      depuis usePosts (choix recommandé pour ce TP)
  },
});
```

**Version pragmatique** : récupérez les posts via `usePosts()` et filtrez ceux dont `author.username === params.username`. Pas besoin d'endpoint supplémentaire.

**Version avancée**: Ajouter un endpoint coté server permettant de récupérer les posts du user connecté. 

## Étape G — adapter le `<Header>`

```tsx
const { state, logout } = useAuth();
// ...
{state.status === "authed" ? (
  <>
    <Link to={`/profile/${state.user.username}`}>@{state.user.username}</Link>
    <button onClick={logout}>Déconnexion</button>
  </>
) : (
  <Link to="/login">Connexion</Link>
)}
```

## Étape H — retirer `VITE_DEV_TOKEN`

Dans `.env.local`, supprimez la ligne `VITE_DEV_TOKEN=...`.

Dans `src/api/client.ts`, simplifiez :

```tsx
function getToken(): string | null {
  return localStorage.getItem("chirpy.token");
}
```

## Critères de validation

| | Critère |
|---|---|
| ✅ | Taper `/feed` sans être connecté → redirection vers `/login`. |
| ✅ | Login avec `alice` / `alice123` → redirection vers `/feed`, header affiche `@alice`. |
| ✅ | Logout → redirection (ou reload) puis `/feed` redirige vers `/login`. |
| ✅ | F5 sur `/feed` en étant connecté → reste sur `/feed` (token persisté + `/auth/me`). |
| ✅ | Login invalide → message d'erreur, pas de redirection. |
| ✅ | Register nouveau compte → redirection `/feed`. |
| ✅ | Créer un post en étant connecté apparaît dans `/profile/:username`. |
| ✅ | Aucun `any`, `npm run typecheck` vert. |

## Pièges classiques

- **F5 reset l'auth ?** Votre `AuthProvider` ne lit pas le token au mount. Ajoutez un `useEffect(() => { ... }, [])` qui appelle `/auth/me`.
- **Redirection en boucle ?** Vérifiez que `/login` n'est PAS protégée.
- **`useAuth must be used inside AuthProvider` ?** `<AuthProvider>` doit envelopper `<BrowserRouter>` (ou inversement, mais pas à l'extérieur des routes).
- **Token envoyé au login ?** Non, `/auth/login` est public. Le token **résultat** est stocké ensuite.

## Bonus (si fini avant 1h15)

1. **Déconnexion automatique sur 401** : si le backend renvoie 401, `AuthProvider` doit faire logout. Pattern : événement global ou intercepteur dans `apiFetch`.
2. **Indicateur de loading initial** : pendant que `/auth/me` résout, afficher un splash `<p>Vérification…</p>` plutôt que de flasher `/login`.
3. **Profil avec ses propres posts** en temps réel (même pattern que `usePosts`, filtré par `username`).

## Aide

Bloqué sur `useReducer` ? Commencez par `useState<AuthState>` et refactorez ensuite.

Bloqué sur `<Navigate state={{ from }}>` ? Relisez la slide « Après login : rediriger où ? ».
