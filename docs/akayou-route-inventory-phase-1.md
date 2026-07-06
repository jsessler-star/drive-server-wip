# AKAYOU Route Inventory - Phase 1

Repository: `jsessler-star/drive-server-wip`
Branch: `akayou/repo-structure-audit`
Scope: first-pass controller and route inventory for core Drive surfaces.

> Status: Phase 1 baseline. This document intentionally covers the confirmed core controllers first. It does not claim full API completeness yet.

## Global API context

`src/main.ts` sets the global prefix to `api`, so controller paths below resolve under `/api/...` unless explicitly mounted otherwise.

## Controller inventory covered in Phase 1

| Controller | Base path | Primary domain | Status |
|---|---|---|---|
| `FileController` | `/api/files` | Drive file metadata, versioning, movement, thumbnails, deletion | inventoried |
| `FolderController` | `/api/folders` | Folder creation, content, metadata, tree, stats, movement, deletion | inventoried |
| `AuthController` | `/api/auth` | Login, access, logout, TFA, credential verification, CLI/Rclone access | inventoried |
| `UserController` | `/api/users` | Registration, account/user flows, recovery/profile/security/device surfaces | partial-first-pass |

## FileController: `/api/files`

Source: `src/modules/file/file.controller.ts`

Observed route groups:

- `POST /api/files/` - create file.
- `GET /api/files/count` - count drive/orphan/trashed files.
- `GET /api/files/limits` - get file limits for user tier.
- `GET /api/files/:uuid/meta` - get file metadata.
- `GET /api/files/:uuid/versions` - list file versions.
- `DELETE /api/files/:uuid/versions/:versionId` - delete file version.
- `POST /api/files/:uuid/versions/:versionId/restore` - restore file version.
- `PUT /api/files/:uuid` - replace file.
- `PUT /api/files/:uuid/meta` - update file metadata / rename-style operation.
- `GET /api/files/` - list files using status/update/pagination/sort query DTO.
- `PATCH /api/files/:uuid` - move file.
- `GET /api/files/recents` - get recent files.
- `GET /api/files/meta?path=...` - get file metadata by path.
- `POST /api/files/thumbnail` - create thumbnail.
- `DELETE /api/files/:uuid` - permanently delete file by UUID.
- `DELETE /api/files/:bucketId/:fileId` - delete file from storage by legacy bucket/file id.

Notes:

- Uses `SharingPermissionsGuard`, `UploadGuard`, workspace in-behalf validation and storage notification events in several write paths.
- Contains legacy/id-based compatibility endpoint for bucket/file id deletion.
- Contains warning path for clients still sending `fileId` rather than `fileUuid` for thumbnails.

## FolderController: `/api/folders`

Source: `src/modules/folder/folder.controller.ts`

Observed route groups:

- `POST /api/folders/` - create one or multiple folders.
- `GET /api/folders/count` - count drive/orphan/trashed folders.
- `DELETE /api/folders/?status=orphan` - delete orphan folders; trashed deletion is not implemented here.
- `GET /api/folders/content/:uuid/files` - list files inside folder by UUID.
- `GET /api/folders/:id/files` - deprecated id-based folder files.
- `GET /api/folders/:id/file` - deprecated id-based file existence check.
- `GET /api/folders/content/:uuid/folders` - list child folders by UUID.
- `GET /api/folders/content/:uuid/folders/existence` - deprecated folder-existence check.
- `POST /api/folders/content/:uuid/folders/existence` - check child folder existence.
- `POST /api/folders/content/:uuid/files/existence` - check file existence in folder.
- `GET /api/folders/content/:uuid` - get current folder with children and files.
- `GET /api/folders/:id/folders` - deprecated id-based child-folder listing.
- `GET /api/folders/` - list folders using status/update/pagination/sort query DTO.
- `GET /api/folders/:uuid/meta` - get folder metadata.
- `GET /api/folders/:uuid/stats` - get nested folder statistics.
- `GET /api/folders/:uuid/ancestors` - get folder ancestors, workspace-aware.
- `GET /api/folders/:uuid/tree` - get folder tree.
- `GET /api/folders/:id/metadata` - deprecated id-based metadata endpoint.
- `PUT /api/folders/:uuid/meta` - update folder metadata / rename-style operation.
- `GET /api/folders/:uuid/size` - get folder size.
- `PATCH /api/folders/:uuid` - move folder.
- `GET /api/folders/meta?path=...` - get folder metadata by path.
- `DELETE /api/folders/:uuid` - delete folder.

Notes:

- UUID-based routes coexist with deprecated id-based routes.
- Several routes use workspace in-behalf validation and sharing permissions.
- Folder content is split into files, folders, full content, existence checks, stats, tree, and ancestors.

## AuthController: `/api/auth`

Source: `src/modules/auth/auth.controller.ts`

Observed route groups:

- `POST /api/auth/login` - get security details required for login.
- `POST /api/auth/login/access` - access user account.
- `GET /api/auth/logout` - logout current JWT/session.
- `GET /api/auth/tfa` - generate two-factor authentication secret/QR.
- `PUT /api/auth/tfa` - enable/update two-factor authentication.
- `DELETE /api/auth/tfa` - disable two-factor authentication.
- `GET /api/auth/are-credentials-correct` - verify current user credentials.
- `POST /api/auth/cli/login/access` - CLI/Rclone platform login access.

Notes:

- Public endpoints include login, login/access and CLI login/access.
- TFA operations are authenticated and audited.
- CLI/Rclone access is checked against feature-limit platform access.

## UserController: `/api/users`

Source: `src/modules/user/user.controller.ts`

Observed first-pass route groups from initial read:

- `POST /api/users/` - create/register user.
- `GET /api/users/user/:email` - get user by email and subscription-state context.
- `POST /api/users/pre-created-users/register` - register a pre-created user and auto-accept invite.

Notes:

- The user controller is long and was only partially inventoried in Phase 1.
- It appears to include registration, pre-created-user onboarding, recovery, profile, avatar, credentials, usage/limits and security-related flows. These need Phase 2 extraction.

## Cross-cutting observations

- All controller routes sit under the global `/api` prefix.
- File/folder routes mix newer UUID-based endpoints with deprecated numeric/id-based endpoints.
- Several write routes emit storage notification events after state changes.
- Workspace-aware validation appears central for file/folder sharing contexts.
- Auth is globally guarded via `APP_GUARD` in `AppModule`, with selected public routes marked using the `Public` decorator.
- Swagger metadata is present on many but not all route handlers.

## Phase 2 route inventory targets

1. Complete `UserController` beyond the first 300 lines.
2. Inventory `TrashController`.
3. Inventory `ShareController` and/or `SharingController`.
4. Inventory `SendController`.
5. Inventory `DeviceController`.
6. Inventory `GatewayController`.
7. Inventory `WorkspacesController` surfaces.
8. Inventory `HealthController`.
9. Produce consolidated route matrix with method, path, controller, auth/public status, DTOs and side effects.
