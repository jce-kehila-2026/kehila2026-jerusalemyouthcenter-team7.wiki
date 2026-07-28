# Architecture and DB Design

# Architecture and DB Design

## System Architecture
The system follows a layered architecture that separates concerns into four main layers: Presentation, Application, Domain, and Data.
This design improves maintainability, scalability, and flexibility, allowing each layer to evolve independently.

<img width="767" height="831" alt="Architecture" src="https://github.com/user-attachments/assets/4c7a338a-7d1b-4189-904c-671f0d3edea7" />

### Presentation Layer
Built with **Expo Router** (file-based routing) — every file under `app/` is a screen/route. The entry point `app/index.tsx` redirects to `/(auth)/login` or `/(tabs)` based on auth state. Screens render conditionally based on `user.role` (Singer / Admin / Super Admin), so admins see full CRUD controls while singers see a read/participate-only view of the same screens. Styling uses `StyleSheet.create()` throughout, with shared tokens in `constants/theme.ts` (colors, spacing, typography).

### Application Layer
React Context providers hold cross-screen state: `AuthContext` (session, role, login/logout, force-password-change) and `EventsContext` (events CRUD, mounted only inside the tabs group). Business logic is further wrapped in dedicated services under `src/data/` (`studentService`, `notificationService`, `messageService`, `leaderboardService`, `presenceService`, `storageService`), so screens never call Firestore directly.

### Domain Layer
Shared TypeScript types (`src/firebase/interfaces.ts`) and role rules define what each user type can do. The same role logic is enforced twice — once in the UI (conditional rendering) and once server-side in `firestore.rules`, which distinguishes `singer`, `admin`, and `super-admin` for every collection.

### Data Layer
All persistence goes through **Firebase**: Firestore (real-time database), Storage (files/media), Auth (email/password + native SMS OTP), and Cloud Functions (server-side password reset). `src/firebase/firebase.ts` is the single initialization point — screens and services always import `db`/`auth`/`storage` from there.

---

## Database Design (ERD)
The database is designed using a document model (Cloud Firestore) that represents the core entities and their relationships, such as users, events, messages, and attendance.
It supports efficient data management and real-time consistency across the system via `onSnapshot` listeners.

<img width="1234" height="1600" alt="Database" src="https://github.com/user-attachments/assets/23a66be1-abc7-4076-acb1-80e40aea8f05" />

### Firestore Collections

Verified against the live Firestore console (17 collections):

| Collection | Description |
|---|---|
| `achievements` | Custom achievement badge definitions |
| `attendance` | Attendance records per event (present / absent / late / excused) |
| `chat_groups` | Group chat definitions — name, members (UIDs), created_by |
| `events` | Choir events — title, date, time, location, group |
| `form_submissions` | Student submission records for a given form |
| `forms` | Forms & surveys created by admins |
| `groups` | Choir year groups |
| `join_requests` | Pending singer join requests awaiting admin approval/rejection |
| `leaderboard` | Singer rankings (points, voice type) |
| `leaderboard_config` | Active challenge configuration for the leaderboard |
| `library` | Music library — files (Storage) + YouTube links |
| `messages` | Direct and group chat messages |
| `metadata` | *To confirm with the team — app-level metadata not yet documented* |
| `notifications` | Notifications — title, body, type, is_read, target_uid |
| `rejection` | *To confirm with the team — likely paired with `join_requests` for rejected applications* |
| `rsvps` | *To confirm with the team — event RSVP/response records; not the same as the `event_students` collection referenced in the codebase, which doesn't appear in the live console (possibly unused/empty)* |
| `users` | Unified user profiles — name, role, phone, group_id, is_online, last_seen, awarded_achievements |
| `voice_types` | Available voice types *(code/README reference this as `voice-types` with a hyphen — worth double-checking the actual name in use)* |

### Security
- Every read/write requires Firebase Authentication.
- Role-based access is enforced in `firestore.rules` (helper functions `isAdmin()`, `isSuperAdmin()`, `isSinger()`), and Storage rules require authentication for all operations.
- Biometric login credentials are stored only on-device via `expo-secure-store` (AES-encrypted) and are never sent to the server.

<img width="767" height="831" alt="Architecture" src="https://github.com/user-attachments/assets/4c7a338a-7d1b-4189-904c-671f0d3edea7" />

## Database Design (ERD)
The database is designed using a relational model that represents the core entities and their relationships, such as users, events, messages, and attendance.  
It supports efficient data management and ensures consistency across the system.

<img width="1234" height="1600" alt="Database" src="https://github.com/user-attachments/assets/23a66be1-abc7-4076-acb1-80e40aea8f05" />