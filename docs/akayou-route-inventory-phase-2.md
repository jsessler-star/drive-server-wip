# AKAYOU Route Inventory - Phase 2

Repository: `jsessler-star/drive-server-wip`
Branch: `akayou/repo-structure-audit`
Scope: extended controller inventory after Phase 1.

> Status: Phase 2 baseline. This adds the larger user/account, trash, sharing, send, device, gateway, workspace and health surfaces. It is still an audit document, not a runtime-generated OpenAPI export.

## Newly covered controllers

| Controller | Base path | Primary domain | Phase 2 status |
|---|---|---|---|
| `UserController` | `/api/users` | registration, credentials, recovery, profile, avatar, usage, limits, email, deactivation, payments tracking | extended |
| `TrashController` | `/api/storage/trash` | paginated trash, move to trash, empty trash, permanent deletion | inventoried |
| `ShareController` | `/api/storage/share` | legacy sharing domains | inventoried |
| `SharingController` | `/api/sharings` | public/private sharings, invites, roles, shared folders/files, shared-with management | inventoried |
| `SendController` | `/api/links` | public send links | inventoried |
| `DeviceController` | `/api/device` | device context from user-agent | inventoried |
| `GatewayController` | `/api/gateway` | gateway-authenticated workspace/user/payment/limit operations | inventoried |
| `WorkspacesController` | `/api/workspaces` | workspace members, teams, files, folders, sharing, trash, logs, access | high-level inventoried |
| `HealthController` | `/api/health` | liveness/readiness probes | inventoried |

## UserController: `/api/users`

Source: `src/modules/user/user.controller.ts`

Phase 1 already covered:

- `POST /api/users/` - create/register user.
- `GET /api/users/user/:email` - get user by email and subscription-state context.
- `POST /api/users/pre-created-users/register` - register pre-created user and auto-accept invite.

Additional observed route groups:

- `POST /api/users/pre-create` - pre-create user.
- `GET /api/users/c/:uuid` - deprecated user credentials endpoint.
- `GET /api/users/refresh` - refresh session token.
- `GET /api/users/cli/refresh` - CLI token refresh with feature-limit check.
- `GET /api/users/avatar/refresh` - refresh cached avatar URL.
- `PATCH /api/users/password` - change password; restricted to web client.
- `POST /api/users/recover-account` - request account recovery.
- `POST /api/users/unblock-account` - request account unblock email.
- `PUT /api/users/unblock-account` - unblock account using token.
- `PUT /api/users/recover-account` - deprecated account recovery.
- `PUT /api/users/recover-account-v2` - current account recovery/reset.
- `PUT /api/users/legacy-recover-account` - legacy backup-file recovery.
- `GET /api/users/public-key/:email` - deprecated public key lookup.
- `PUT /api/users/public-key/:email` - retrieve or pre-create public key.
- `POST /api/users/attempt-change-email` - start email-change attempt.
- `POST /api/users/attempt-change-email/:encryptedAttemptChangeEmailId/accept` - accept email change.
- `GET /api/users/attempt-change-email/:encryptedAttemptChangeEmailId/verify-expiration` - check change-email attempt expiry.
- `GET /api/users/meet-token/beta` - beta Meet token.
- `GET /api/users/meet-token/anon` - public anonymous Meet token for valid room.
- `POST /api/users/notification-token` - register notification token.
- `POST /api/users/email-verification/send` - send verification email.
- `POST /api/users/email-verification` - verify email.
- `PATCH /api/users/profile` - update profile.
- `PUT /api/users/avatar` - upload user avatar.
- `DELETE /api/users/avatar` - delete user avatar.
- `POST /api/users/deactivation/send` - send account deactivation email.
- `POST /api/users/deactivation/confirm` - confirm account deactivation.
- `GET /api/users/usage` - user storage usage and threshold check.
- `GET /api/users/limit` - user storage limit.
- `GET /api/users/me/upload-status` - whether user has uploaded files.
- `GET /api/users/generate-mnemonic` - generate mnemonic; public.
- `POST /api/users/payments/incomplete-checkout` - track incomplete checkout via Klaviyo.

Risk/attention notes:

- Account recovery, password update, mnemonic generation, public-key pre-creation and email-change flows are security-sensitive.
- Some endpoints are public but protected by captcha or timing consistency; classify these separately in a threat model.
- Password update is explicitly limited to the web client.
- CLI refresh and CLI login are tier/feature-limited surfaces.

## TrashController: `/api/storage/trash`

Source: `src/modules/trash/trash.controller.ts`

Observed route groups:

- `GET /api/storage/trash/paginated` - paginated trash content by `type=files|folders`.
- `POST /api/storage/trash/add` - move file/folder items to trash.
- `DELETE /api/storage/trash/all` - empty trash.
- `DELETE /api/storage/trash/all/request` - request/execute empty trash path.
- `DELETE /api/storage/trash/` - delete selected items from trash.
- `DELETE /api/storage/trash/file/:fileId` - delete a single file from trash by legacy file id.
- `DELETE /api/storage/trash/folder/:folderId` - delete a single folder from trash by legacy folder id.

Risk/attention notes:

- This surface contains destructive operations and should be tested with fixture data only.
- It still accepts both UUID and legacy numeric/id forms in places.
- Move-to-trash emits storage notifications and logs paid-user trash activity.

## ShareController: `/api/storage/share`

Source: `src/modules/share/share.controller.ts`

Observed route:

- `GET /api/storage/share/domains` - public, deprecated route for sharing-link domains.

## SharingController: `/api/sharings`

Source: `src/modules/sharing/sharing.controller.ts`

Observed route groups:

Public sharing metadata and content:

- `GET /api/sharings/:sharingId/meta` - public sharing metadata; requires code and optional `x-share-password`.
- `GET /api/sharings/public/:sharingId/item` - public sharing item info.
- `GET /api/sharings/public/items/:sharedFolderId/files` - public files in shared folder.
- `GET /api/sharings/public/items/:sharedFolderId/folders` - public folders in shared folder.
- `GET /api/sharings/public/:id/folder/size` - public shared-folder size.
- `GET /api/sharings/public/domains` - public share domains.

Private/authenticated sharing management:

- `PATCH /api/sharings/:sharingId/password` - set/edit public-sharing password.
- `DELETE /api/sharings/:sharingId/password` - remove sharing password.
- `GET /api/sharings/:itemType/:itemId/invites` - get invites for file/folder item.
- `PUT /api/sharings/:itemType/:itemId/type` - change sharing type.
- `GET /api/sharings/:itemType/:itemId/type` - deprecated sharing-type lookup.
- `GET /api/sharings/:itemType/:itemId/info` - item sharing status/info.
- `GET /api/sharings/invites` - invitations received by user.
- `POST /api/sharings/invites/send` - send sharing invite.
- `GET /api/sharings/invites/:id/validate` - public invitation validation.
- `POST /api/sharings/invites/:id/accept` - accept sharing invitation.
- `DELETE /api/sharings/invites/:id` - remove invitation.
- `GET /api/sharings/items/:sharedFolderId/folders` - folders inside private shared folder.
- `GET /api/sharings/items/:sharedFolderId/files` - files inside private shared folder.
- `POST /api/sharings/` - create public sharing.
- `DELETE /api/sharings/:itemType/:itemId` - stop sharing item.
- `GET /api/sharings/roles` - list sharing roles.
- `GET /api/sharings/:sharingId/role` - get current user role in sharing.
- `PUT /api/sharings/:sharingId/role` - update sharing role.
- `DELETE /api/sharings/:sharingId/roles/:sharingRoleId` - delete sharing role.
- `GET /api/sharings/shared-with-me/folders` - folders shared with user.
- `GET /api/sharings/shared-by-me/folders` - folders shared by user.
- `GET /api/sharings/folders` - all folders shared by/with user.
- `GET /api/sharings/files` - all files shared by/with user.
- `GET /api/sharings/shared-with/:itemType/:itemId` - users with access to item.
- `GET /api/sharings/shared-with/:folderId` - folder-specific legacy/shared-with listing.
- `DELETE /api/sharings/:itemType/:itemId/users/:userId` - remove user from shared item.

Risk/attention notes:

- Public sharing endpoints depend on code/token/password conventions.
- Authenticated sharing operations use workspace in-behalf guards in several write paths.
- Deprecated route variants and overlapping path shapes should be checked for precedence and ambiguity.

## SendController: `/api/links`

Source: `src/modules/send/send.controller.ts`

Observed route groups:

- `POST /api/links/` - public send-link creation; captcha guarded; allows optional authenticated user.
- `GET /api/links/:linkId` - public send-link lookup; honors `x-send-password` for protected links.

Risk/attention notes:

- Public creation endpoint has receiver-count validation but is still a public/captcha-gated surface.
- Protected links depend on request header password handling.

## DeviceController: `/api/device`

Source: `src/modules/device/device.controller.ts`

Observed route:

- `POST /api/device/context` - public + basic-auth guarded device-context lookup from request/body user-agent.

## GatewayController: `/api/gateway`

Source: `src/modules/gateway/gateway.controller.ts`

Observed route groups:

Workspace gateway operations:

- `POST /api/gateway/workspaces` - initialize workspace.
- `PATCH /api/gateway/workspaces` - update workspace tier/storage/seats.
- `PUT /api/gateway/workspaces/storage` - deprecated workspace storage update.
- `POST /api/gateway/workspaces/:workspaceId/storage/upgrade-check` - storage-plan-change precheck.
- `DELETE /api/gateway/workspaces` - destroy workspace.

User gateway operations:

- `GET /api/gateway/users?email=...` - get user details.
- `GET /api/gateway/users/credentials?email=...` - get user credentials.
- `GET /api/gateway/users/storage/stackability` - check user storage expansion.
- `PATCH /api/gateway/users/:uuid` - update user tier/storage.
- `POST /api/gateway/users/failed-payment` - failed payment notification.
- `GET /api/gateway/users/:uuid/limits/overrides` - get user limit overrides.
- `PUT /api/gateway/users/:uuid/limits/overrides` - override user feature limit.

Risk/attention notes:

- `GatewayController` disables global auth and relies on `GatewayGuard` + gateway bearer auth.
- It can create/delete workspaces, update plans/storage, read user credentials, handle payment failure and override limits. This is high-privilege.

## WorkspacesController: `/api/workspaces`

Source: `src/modules/workspaces/workspaces.controller.ts`

High-level observed route groups:

Workspace discovery/invitations:

- `GET /api/workspaces/` - available workspaces for current user.
- `GET /api/workspaces/pending-setup` - owner workspaces pending setup.
- `GET /api/workspaces/invitations/` - current user pending invitations.
- `POST /api/workspaces/invitations/accept` - accept workspace invite.
- `GET /api/workspaces/invitations/:inviteId/validate` - public invite validation.
- `DELETE /api/workspaces/invitations/:inviteId` - decline/remove invitation.

Teams/members:

- `GET /api/workspaces/teams/:teamId/members` - team members.
- `PATCH /api/workspaces/teams/:teamId` - edit team.
- `DELETE /api/workspaces/:workspaceId/teams/:teamId` - delete team.
- `POST /api/workspaces/teams/:teamId/user/:userUuid` - add user to team.
- `DELETE /api/workspaces/teams/:teamId/user/:userUuid` - remove user from team.
- `PATCH /api/workspaces/:workspaceId/teams/:teamId/manager` - change team manager.
- `GET /api/workspaces/:workspaceId/members` - workspace members.
- `POST /api/workspaces/:workspaceId/members/invite` - invite workspace member.
- `PATCH /api/workspaces/:workspaceId/teams/:teamId/members/:memberId/role` - change member role.
- `DELETE /api/workspaces/:workspaceId/members/leave` - leave workspace.
- `GET /api/workspaces/:workspaceId/members/:memberId` - workspace member details.
- `PATCH /api/workspaces/:workspaceId/members/:memberId/deactivate` - deactivate workspace member.
- `PATCH /api/workspaces/:workspaceId/members/:memberId/activate` - activate workspace member.
- `DELETE /api/workspaces/:workspaceId/members/:memberId` - remove member.

Workspace setup/details/assets:

- `PATCH /api/workspaces/:workspaceId/setup` - setup initialized workspace.
- `POST /api/workspaces/:workspaceId/avatar` - upload workspace avatar.
- `DELETE /api/workspaces/:workspaceId/avatar` - delete workspace avatar.
- `GET /api/workspaces/:workspaceId/credentials` - get workspace credentials.
- `GET /api/workspaces/:workspaceId/usage` - workspace usage.
- `PATCH /api/workspaces/:workspaceId/members/:memberId/usage` - change member assigned space.
- `GET /api/workspaces/:workspaceId` - workspace details.
- `PATCH /api/workspaces/:workspaceId` - edit workspace details.
- `GET /api/workspaces/:workspaceId/access/logs` - access logs.

Workspace file/folder/shared/trash:

- `GET /api/workspaces/:workspaceId/files` - workspace files.
- `GET /api/workspaces/:workspaceId/folders` - workspace folders.
- `POST /api/workspaces/:workspaceId/files` - create workspace file.
- `POST /api/workspaces/:workspaceId/folders` - create workspace folder.
- `POST /api/workspaces/:workspaceId/shared/` - share file/folder to workspace/team.
- `GET /api/workspaces/:workspaceId/teams/:teamId/shared/files` and `GET /api/workspaces/:workspaceId/shared/files` - shared files.
- `GET /api/workspaces/:workspaceId/teams/:teamId/shared/folders` and `GET /api/workspaces/:workspaceId/shared/folders` - shared folders.
- `GET /api/workspaces/:workspaceId/teams/:teamId/shared/:sharedFolderId/folders` and `/shared/:sharedFolderId/folders` - folders in shared folder.
- `GET /api/workspaces/:workspaceId/teams/:teamId/shared/:sharedFolderId/files` and `/shared/:sharedFolderId/files` - files in shared folder.
- `GET /api/workspaces/:workspaceId/shared/:itemType/:itemId/shared-with` - users and teams an item is shared with.
- `GET /api/workspaces/:workspaceId/trash` - workspace trash for current member.
- `DELETE /api/workspaces/:workspaceId/trash` - empty current member workspace trash.
- `GET /api/workspaces/:workspaceId/folders/:folderUuid/folders` - folders in folder.
- `GET /api/workspaces/:workspaceId/folders/:folderUuid/files` - files in folder.
- `GET /api/workspaces/:workspaceId/fuzzy/:search` - search workspace content.
- `GET /api/workspaces/:workspaceId/:itemType/:uuid/ancestors` - item ancestors with sharing permission check.

Risk/attention notes:

- Workspace routes are role-gated using `WorkspaceGuard` and `WorkspaceRequiredAccess`.
- Owner-level routes include invitations, member activation/deactivation/removal, assigned space, setup, logs and workspace edits.
- Member-level routes include content, shared item, trash and search surfaces.
- Some route definitions use arrays, meaning one handler exposes multiple equivalent paths.

## HealthController: `/api/health`

Source: `src/infrastructure/health/health.controller.ts`

Observed routes:

- `GET /api/health/live` - liveness probe.
- `GET /api/health/ready` - readiness probe with service checks.

Risk/attention notes:

- Global auth is disabled, but `HealthTokenGuard` protects the controller.

## Phase 2 cross-cutting findings

1. Several public endpoints exist: login/access, account recovery request, email verification, public sharing, send links, invitation validation, mnemonic generation and public domains.
2. High-privilege gateway routes rely on a specialized `GatewayGuard` after disabling global auth.
3. Destructive operations exist across trash, file/folder deletion, gateway workspace deletion and workspace member removal.
4. Legacy/deprecated endpoints remain active in user, folder, sharing, gateway and trash surfaces.
5. File/folder/workspace/sharing domains are strongly interdependent through guards, notifications, workspace context and item UUID routing.

## Recommended Phase 3

1. Generate a consolidated route matrix: `method | path | controller | public/auth/gateway/health | guard | DTO | side effects | deprecation`.
2. Build security map for public routes and high-privilege gateway/workspace/trash routes.
3. Build database model and migration inventory.
4. Compare route inventory against generated Swagger/OpenAPI once the app can run locally.
