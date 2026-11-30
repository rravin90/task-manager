# Task manager

The React dashboard and Flutter app share one Laravel API and one SQLite database. Create a task on either device, then refresh the other client to see the change.

## 1. Start the API

Use PHP 8.2 or later, Composer 2, and the PDO SQLite extension. In the repository root, run:

```sh
cd backend
composer install
php -r "copy('.env.example', '.env');"
php artisan key:generate
php -r "if (!file_exists('database/database.sqlite')) touch('database/database.sqlite');"
php artisan migrate --seed
php artisan serve --host=0.0.0.0 --port=8000
```

Run the copy and key generation commands only during first-time setup. Open `http://127.0.0.1:8000/api/tasks` to see the five sample tasks. Keep this terminal open.

## 2. Start the web dashboard

Use Node.js 22.12 or later. Open another terminal at the repository root:

```sh
cd web
npm ci
npm run dev
```

Open the local URL printed by Vite. The development server forwards `/api` requests to Laravel on port 8000. To use a different server, set `VITE_API_BASE_URL` in `web/.env.local` to that server’s API URL and restart Vite. Use `npm run build` to type-check the code and create a production build.

## 3. Run the mobile app

Use Flutter 3.35 or later with an Android emulator, a connected Android phone, or an iOS simulator on macOS. From a third terminal:

```sh
cd mobile
flutter pub get
flutter run
```

The Android emulator uses `http://10.0.2.2:8000/api` by default. The base URL is configured in `mobile/lib/config.dart`. Override it at launch for another device:

| Device | Command |
| --- | --- |
| iOS simulator | `flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8000/api` |
| Physical phone | `flutter run --dart-define=API_BASE_URL=http://YOUR_COMPUTER_LAN_IP:8000/api` |

For a physical phone, use the same Wi-Fi network as the API server. Open the API URL in the phone’s browser first to check connectivity. Android debug builds allow local HTTP. Use HTTPS for a deployed API.

## API

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/api/tasks` | Newest tasks first. Optional `status` and `search` query parameters filter by status and title. |
| POST | `/api/tasks` | Create a task. The title is required. Returns 201 and the saved task. |
| PATCH | `/api/tasks/{id}` | Update any supplied task fields. Returns the updated task. |
| DELETE | `/api/tasks/{id}` | Delete a task. Returns 204. |

Titles are limited to 255 characters. Description is optional. Status is `pending` or `completed` and defaults to `pending`. Priority is `low`, `medium`, or `high` and defaults to `medium`. Successful reads and writes return a `data` field. Invalid input returns 422.

## Check the shared workflow

1. Create a high-priority task on the web dashboard.
2. Refresh the phone app and mark the task complete.
3. On the web, select **Completed** and search for the title.
4. Delete the task and refresh the phone to confirm it disappeared.

With the API running, execute `node checks/api.mjs` from the repository root to exercise creation, filtering, partial updates, validation, and deletion. In `mobile/`, run `flutter analyze` and `flutter test` for the client checks.
