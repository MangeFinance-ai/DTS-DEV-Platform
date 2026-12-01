# Tables — DTS-DEV-Platform (generated)

Source of each table: `live-structure-snapshot` (structure-only dump of the live schema, most reliable), `migration` (tracked history) or `proposal` (unapplied). Column lists are the last definition seen. Tables created outside tracked migrations and absent from the snapshot are NOT listed — see the README's Known gaps. Verify against DEV before relying on a column.

## `admin.access_change_audit`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `access_change_audit_id` (PK) | bigint | no |  |  |
| `action` | text | no |  |  |
| `actor_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `target_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `role_id` | bigint | yes |  | admin.role(role_id) |
| `previous_role_ids` | bigint[] | no | '{}' |  |
| `resulting_role_ids` | bigint[] | no | '{}' |  |
| `interface_ids` | bigint[] | no | '{}' |  |
| `rows_created` | int | no | 0 |  |
| `rows_reactivated` | int | no | 0 |  |
| `rows_deactivated` | int | no | 0 |  |
| `rows_unchanged` | int | no | 0 |  |
| `created_at` | timestamptz | no | now() |  |
| `actor_auth_user_id` | uuid | yes |  | auth.users(id) |
| `target_auth_user_id` | uuid | yes |  | auth.users(id) |

Constraints:
- `constraint access_change_audit_action_check check (action in ('ASSIGN', 'REMOVE'))`
- `access_change_audit_actor_auth_user_id_fkey: FOREIGN KEY (actor_auth_user_id) references auth.users (id) on delete set null`
- `access_change_audit_target_auth_user_id_fkey: FOREIGN KEY (target_auth_user_id) references auth.users (id) on delete set null`

## `admin.app_error_code`

Source: proposal · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `error_code` (PK) | text | no |  |  |
| `application_id` | bigint | no |  | admin.application(application_id) |
| `module` | text | no |  |  |
| `severity` | text | no | 'error' |  |
| `sqlstate_code` | char(5) | no | 'P0001' |  |
| `user_message` | text | no |  |  |
| `internal_detail` | text | yes |  |  |
| `remediation` | text | yes |  |  |
| `is_retryable` | boolean | no | false |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamptz | no | now() |  |
| `updated_at` | timestamptz | no | now() |  |

## `admin.app_error_log`

Source: proposal · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `id` (PK) | uuid | no | gen_random_uuid() |  |
| `organization_id` | bigint | no |  |  |
| `correlation_id` | uuid | no | gen_random_uuid() |  |
| `error_code` | text | no |  | admin.app_error_code(error_code) |
| `context` | jsonb | no | '{}'::jsonb |  |
| `occurred_at` | timestamptz | no | now() |  |
| `actor` | uuid | yes |  |  |

Constraints:
- `constraint uq_admin_app_error_log_correlation_id unique (correlation_id)`

## `admin.identity_cutover_log`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `log_id` (PK) | bigint | no |  |  |
| `migration` | text | no |  |  |
| `kind` | text | no |  |  |
| `action` | text | no |  |  |
| `row_id` | text | no |  |  |
| `detail` | jsonb | no | '{}'::jsonb |  |
| `created_at` | timestamptz | no | now() |  |

## `admin.integration_oauth_state`

Source: proposal · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `state_hash` (PK) | text | no |  |  |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `provider_code` | text | no |  |  |
| `auth_user_id` | uuid | no |  |  |
| `code_verifier` | text | no |  |  |
| `return_origin` | text | no |  |  |
| `created_at` | timestamptz | no | now() |  |
| `expires_at` | timestamptz | no | now() + interval '10 minutes' |  |

Constraints:
- `integration_oauth_state_provider_code_check: CHECK (provider_code in ('GOOGLE', 'OUTLOOK'))`

## `admin.notification`

Source: proposal · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `notification_id` (PK) | bigint | no |  |  |
| `auth_user_id` | uuid | no |  | auth.users(id) |
| `organization_id` | bigint | yes |  | admin.organization(organization_id) |
| `application_code` | text | yes |  |  |
| `category` | text | no |  |  |
| `title` | text | no |  |  |
| `body` | text | yes |  |  |
| `link_route` | text | yes |  |  |
| `source_table` | text | yes |  |  |
| `source_id` | text | yes |  |  |
| `created_at` | timestamptz | no | now() |  |
| `read_at` | timestamptz | yes |  |  |

## `admin.organization_deletion_manifest`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_deletion_manifest_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  |  |
| `organization_code` | character varying | no |  |  |
| `organization_name` | character varying | no |  |  |
| `parent_organization_id` | bigint | yes |  |  |
| `actor_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `reason` | text | no |  |  |
| `deleted_at` | timestamp with time zone | no | now() |  |
| `descendant_organization_ids` | bigint[] | no | '{}' |  |
| `deletion_counts` | jsonb | no | '{}'::jsonb |  |
| `auth_cleanup_status` | jsonb | no | '[]'::jsonb |  |
| `actor_auth_user_id` | uuid | yes |  |  |

Constraints:
- `organization_deletion_manifest_actor_auth_user_id_fkey: FOREIGN KEY (actor_auth_user_id) references auth.users (id) on delete set null`

## `admin.organization_integration`

Source: proposal · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_integration_id` (PK) | uuid | no | gen_random_uuid() |  |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `provider_code` | text | no |  |  |
| `status` | text | no | 'CONNECTED' |  |
| `config` | jsonb | no | '{}'::jsonb |  |
| `secret_id` | uuid | yes |  |  |
| `secret_hint` | text | yes |  |  |
| `connected_by` | uuid | yes |  |  |
| `connected_at` | timestamptz | no | now() |  |
| `last_checked_at` | timestamptz | yes |  |  |
| `last_check_ok` | boolean | yes |  |  |
| `last_check_message` | text | yes |  |  |
| `updated_at` | timestamptz | no | now() |  |

Constraints:
- `constraint organization_integration_one_per_provider unique (organization_id, provider_code)`
- `organization_integration_provider_code_check: CHECK (provider_code in ('GOOGLE', 'STRIPE', 'MAPBOX', 'OUTLOOK', 'TWILIO'))`

## `admin.organization_owner_designation`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_owner_designation_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `user_id` | bigint | no |  | admin.app_user(user_id) |
| `status` | boolean | no | true |  |
| `designated_by_user_id` | bigint | no |  | admin.app_user(user_id) |
| `designated_at` | timestamptz | no | now() |  |
| `removed_by_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `removed_at` | timestamptz | yes |  |  |
| `updated_at` | timestamptz | no | now() |  |
| `designated_by_auth_user_id` | uuid | yes |  |  |
| `removed_by_auth_user_id` | uuid | yes |  |  |
| `auth_user_id` | uuid | yes |  |  |

Constraints:
- `constraint uq_organization_owner_designation unique (organization_id, user_id)`
- `constraint chk_organization_owner_designation_removal check ( (status and removed_at is null and removed_by_user_id is null) or (not status and removed_at is not null) )`
- `organization_owner_designation_designated_by_auth_user_id_fkey: FOREIGN KEY (designated_by_auth_user_id) references auth.users (id) on delete set null`
- `organization_owner_designation_removed_by_auth_user_id_fkey: FOREIGN KEY (removed_by_auth_user_id) references auth.users (id) on delete set null`
- `organization_owner_designation_auth_user_id_fkey: FOREIGN KEY (auth_user_id) references auth.users (id) on delete set null`
- `chk_organization_owner_designation_removal: CHECK ((status and removed_at is null and removed_by_auth_user_id is null) or ((not status) and removed_at is not null))`
- `uq_organization_owner_designation: UNIQUE (organization_id, auth_user_id)`

## `admin.organization_role_publication_backfill_log`

Source: migration · RLS enabled: not seen

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `log_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `role_id` | bigint | no |  | admin.role(role_id) |
| `action` | text | no |  |  |
| `backfilled_at` | timestamptz | no | now() |  |

## `admin.organization_status_audit`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_status_audit_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `organization_code` | character varying | no |  |  |
| `organization_name` | character varying | no |  |  |
| `actor_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `previous_status` | boolean | no |  |  |
| `new_status` | boolean | no |  |  |
| `reason` | text | yes |  |  |
| `descendant_count` | integer | no | 0 |  |
| `affected_user_count` | integer | no | 0 |  |
| `created_at` | timestamp with time zone | no | now() |  |
| `actor_auth_user_id` | uuid | yes |  |  |

Constraints:
- `organization_status_audit_actor_auth_user_id_fkey: FOREIGN KEY (actor_auth_user_id) references auth.users (id) on delete set null`

## `admin.organization_theme_settings`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_id` (PK) | bigint | no |  | admin.organization(organization_id) |
| `theme_id` | uuid | no |  | admin.themes(theme_id) |
| `updated_by` | bigint | yes |  | admin.app_user(user_id) |
| `updated_at` | timestamptz | no | now() |  |
| `updated_by_auth_user_id` | uuid | yes |  |  |
| `application_code` (PK) | text | no | 'ALL' |  |

Constraints:
- `organization_theme_settings_updated_by_auth_user_id_fkey: FOREIGN KEY (updated_by_auth_user_id) references auth.users (id) on delete set null`
- `organization_theme_settings_application_code_check: CHECK (application_code = 'ALL' or application_code ~ '^[A-Z][A-Z0-9_]*$')`
- `organization_theme_settings_pkey: PRIMARY KEY (organization_id, application_code)`

## `admin.platform_provider`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `singleton` | boolean | no | true |  |
| `designated_at` | timestamptz | no | now() |  |

Constraints:
- `constraint platform_provider_pkey primary key (singleton)`
- `constraint platform_provider_singleton check (singleton)`

## `admin.role_convergence_log`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `log_id` (PK) | bigint | no |  |  |
| `migration` | text | no |  |  |
| `kind` | text | no |  |  |
| `action` | text | no |  |  |
| `role_id` | bigint | yes |  |  |
| `row_id` | text | yes |  |  |
| `detail` | jsonb | no | '{}'::jsonb |  |
| `created_at` | timestamptz | no | now() |  |

## `admin.themes`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `theme_id` (PK) | uuid | no | gen_random_uuid() |  |
| `organization_id` | bigint | yes |  | admin.organization(organization_id) |
| `theme_code` | text | no |  |  |
| `theme_name` | text | no |  |  |
| `description` | text | yes |  |  |
| `theme_mode` | text | no | 'dark' |  |
| `sidebar_background` | admin.hex_color | no |  |  |
| `sidebar_hover` | admin.hex_color | no |  |  |
| `sidebar_selected` | admin.hex_color | no |  |  |
| `page_background` | admin.hex_color | no |  |  |
| `surface_background` | admin.hex_color | no |  |  |
| `elevated_surface` | admin.hex_color | no |  |  |
| `table_header` | admin.hex_color | no |  |  |
| `border_color` | admin.hex_color | no |  |  |
| `primary_color` | admin.hex_color | no |  |  |
| `primary_hover` | admin.hex_color | no |  |  |
| `primary_active` | admin.hex_color | no |  |  |
| `focus_ring` | admin.hex_color | no |  |  |
| `text_primary` | admin.hex_color | no |  |  |
| `text_secondary` | admin.hex_color | no |  |  |
| `danger_color` | admin.hex_color | no |  |  |
| `is_system` | boolean | no | false |  |
| `is_active` | boolean | no | true |  |
| `created_by` | bigint | yes |  | admin.app_user(user_id) |
| `created_at` | timestamptz | no | now() |  |
| `updated_at` | timestamptz | no | now() |  |
| `created_by_auth_user_id` | uuid | yes |  |  |
| `theme_family_code` | text | yes |  |  |
| `primary_foreground` | text | yes |  |  |
| `sidebar_text` | text | yes |  |  |
| `sidebar_selected_text` | text | yes |  |  |
| `link_color` | text | yes |  |  |
| `input_background` | text | yes |  |  |
| `success_color` | text | yes |  |  |
| `success_background` | text | yes |  |  |
| `warning_color` | text | yes |  |  |
| `warning_background` | text | yes |  |  |
| `info_color` | text | yes |  |  |
| `info_background` | text | yes |  |  |
| `danger_foreground` | text | yes |  |  |
| `disabled_text` | text | yes |  |  |
| `disabled_background` | text | yes |  |  |
| `based_on_theme_id` | uuid | yes |  | admin.themes(theme_id) |
| `application_codes` | text[] | no | '{}' |  |
| `style_variant` | text | no | 'standard' |  |

Constraints:
- `constraint themes_system_has_no_org check (is_system = (organization_id is null))`
- `themes_created_by_auth_user_id_fkey: FOREIGN KEY (created_by_auth_user_id) references auth.users (id) on delete set null`
- `themes_style_variant_check: CHECK (style_variant in ('standard', 'glass', 'elevated', 'outline', 'tonal', 'aurora'))`
- `themes_application_codes_check: CHECK (array_position(application_codes, null) is null and not ('' = any(application_codes)) and not ('ALL' = any(application_codes)))`
- `themes_token_hex_check: CHECK ( (primary_foreground is null or primary_foreground ~ '^#[0-9A-Fa-f]{6}$') and (sidebar_text is null or sidebar_text ~ '^#[0-9A-Fa-f]{6}$') and (sidebar_selected_text is null or sidebar_selected_text ~ '^#[0-9A`
- `themes_family_code_check: CHECK (theme_family_code is null or theme_family_code ~ '^[A-Z][A-Z0-9_]*$')`
- `themes_system_scope_check: CHECK (is_system = (organization_id is null))`

## `admin.user_activation_event`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_activation_event_id` (PK) | bigint | no |  |  |
| `app_user_id` | bigint | no |  | admin.app_user(user_id) |
| `event_type` | text | no |  |  |
| `occurred_at` | timestamptz | no | now() |  |
| `metadata` | jsonb | no | '{}'::jsonb |  |
| `auth_user_id` | uuid | yes |  |  |

Constraints:
- `user_activation_event_event_type_check: CHECK (event_type = any (array['INVITATION_CREATED','INVITATION_RESENT','INVITATION_CANCELLED','INVITATION_OPENED','ACTIVATED','ACCOUNT_DISABLED','PASSWORD_SET_BY_ADMIN']))`
- `user_activation_event_auth_user_id_fkey: FOREIGN KEY (auth_user_id) references auth.users (id) on delete set null`

## `admin.user_creation_request`

Source: live-structure-snapshot, migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_creation_request_id` (PK) | bigint | no |  |  |
| `requested_organization_id` | bigint | no |  |  |
| `requested_application_id` | bigint | yes |  |  |
| `requested_role_id` | bigint | yes |  |  |
| `first_name` | "text" | no |  |  |
| `last_name` | "text" | no |  |  |
| `display_name` | "text" | no |  |  |
| `personal_email` | "text" | no |  |  |
| `work_email` | "text" | yes |  |  |
| `phone` | "text" | yes |  |  |
| `address` | "text" | yes |  |  |
| `manager_user_id` | bigint | yes |  |  |
| `requested_start_date` | "date" | yes |  |  |
| `requested_by_user_id` | bigint | no |  |  |
| `requested_at` | timestamp with time zone | no | "now"() |  |
| `approved_by_user_id` | bigint | yes |  |  |
| `approved_at` | timestamp with time zone | yes |  |  |
| `rejected_by_user_id` | bigint | yes |  |  |
| `rejection_reason` | "text" | yes |  |  |
| `provisioned_by_user_id` | bigint | yes |  |  |
| `provisioned_at` | timestamp with time zone | yes |  |  |
| `created_app_user_id` | bigint | yes |  |  |
| `status` | "text" | no | 'Draft'::"text" |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "chk_user_creation_request_rejection_reason" CHECK ((("status" <> 'Rejected'::"text") OR (("rejection_reason" IS NOT NULL) AND ("btrim"("rejection_reason") <> ''::"text"))))`
- `CONSTRAINT "chk_user_creation_request_status" CHECK (("status" = ANY (ARRAY['Draft'::"text", 'Submitted'::"text", 'Approved'::"text", 'Rejected'::"text", 'Provisioned'::"text", 'Invitation Sent'::"text", 'Activated'::"text", 'Retired'::"tex`
- `user_creation_request_pkey: PRIMARY KEY ("user_creation_request_id")`
- `user_creation_request_approved_by_user_id_fkey: FOREIGN KEY ("approved_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_created_app_user_id_fkey: FOREIGN KEY ("created_app_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_manager_user_id_fkey: FOREIGN KEY ("manager_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_provisioned_by_user_id_fkey: FOREIGN KEY ("provisioned_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_rejected_by_user_id_fkey: FOREIGN KEY ("rejected_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_requested_application_id_fkey: FOREIGN KEY ("requested_application_id") REFERENCES "core"."application"("application_id")`
- `user_creation_request_requested_by_user_id_fkey: FOREIGN KEY ("requested_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_creation_request_requested_organization_id_fkey: FOREIGN KEY ("requested_organization_id") REFERENCES "core"."organization"("organization_id")`
- `user_creation_request_requested_role_id_fkey: FOREIGN KEY ("requested_role_id") REFERENCES "core"."role"("role_id")`

## `admin.user_creation_request_assignment`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_creation_request_assignment_id` (PK) | bigint | no |  |  |
| `user_creation_request_id` | bigint | no |  | admin.user_creation_request(user_creation_request_id) |
| `organization_id` | bigint | no |  | admin.organization(organization_id) |
| `application_id` | bigint | no |  | admin.application(application_id) |
| `role_id` | bigint | no |  | admin.role(role_id) |
| `status` | boolean | no | true |  |
| `created_at` | timestamptz | no | now() |  |
| `updated_at` | timestamptz | no | now() |  |

Constraints:
- `constraint uq_user_creation_request_assignment_pair unique (user_creation_request_id, organization_id, application_id, role_id)`

## `admin.user_creation_request_status_history`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_creation_request_status_history_id` (PK) | bigint | no |  |  |
| `user_creation_request_id` | bigint | no |  | admin.user_creation_request(user_creation_request_id) |
| `previous_status` | text | yes |  |  |
| `next_status` | text | no |  |  |
| `changed_by_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `changed_at` | timestamptz | no | now() |  |
| `reason` | text | yes |  |  |
| `correlation_id` | text | yes |  |  |
| `changed_by_auth_user_id` | uuid | yes |  |  |

Constraints:
- `constraint chk_user_creation_request_status_history_next check ( next_status in ('Draft', 'Submitted', 'Approved', 'Rejected', 'Provisioned', 'Invitation Sent', 'Invitation Cancelled', 'Activated', 'Retired') )`
- `user_creation_request_status_history_changed_by_auth_user_id_fk: FOREIGN KEY (changed_by_auth_user_id) references auth.users (id) on delete set null`

## `admin.user_invitation`

Source: migration · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_invitation_id` (PK) | bigint | no |  |  |
| `app_user_id` | bigint | no |  | admin.app_user(user_id) |
| `token_hash` | text | no |  |  |
| `created_by_user_id` | bigint | yes |  | admin.app_user(user_id) |
| `created_at` | timestamptz | no | now() |  |
| `expires_at` | timestamptz | no |  |  |
| `opened_at` | timestamptz | yes |  |  |
| `used_at` | timestamptz | yes |  |  |
| `cancelled_at` | timestamptz | yes |  |  |
| `superseded_at` | timestamptz | yes |  |  |
| `auth_user_id` | uuid | yes |  |  |
| `created_by_auth_user_id` | uuid | yes |  |  |

Constraints:
- `constraint chk_user_invitation_expiry check (expires_at > created_at)`
- `user_invitation_auth_user_id_fkey: FOREIGN KEY (auth_user_id) references auth.users (id) on delete set null`
- `user_invitation_created_by_auth_user_id_fkey: FOREIGN KEY (created_by_auth_user_id) references auth.users (id) on delete set null`

## `core.access_change_audit`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `access_change_audit_id` (PK) | bigint | no |  |  |
| `action` | "text" | no |  |  |
| `actor_user_id` | bigint | yes |  |  |
| `target_user_id` | bigint | yes |  |  |
| `organization_id` | bigint | no |  |  |
| `role_id` | bigint | yes |  |  |
| `previous_role_ids` | bigint[] | no | '{}'::bigint[] |  |
| `resulting_role_ids` | bigint[] | no | '{}'::bigint[] |  |
| `interface_ids` | bigint[] | no | '{}'::bigint[] |  |
| `rows_created` | integer | no | 0 |  |
| `rows_reactivated` | integer | no | 0 |  |
| `rows_deactivated` | integer | no | 0 |  |
| `rows_unchanged` | integer | no | 0 |  |
| `created_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "access_change_audit_action_check" CHECK (("action" = ANY (ARRAY['ASSIGN'::"text", 'REMOVE'::"text"])))`
- `access_change_audit_pkey: PRIMARY KEY ("access_change_audit_id")`
- `access_change_audit_actor_user_id_fkey: FOREIGN KEY ("actor_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`
- `access_change_audit_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `access_change_audit_role_id_fkey: FOREIGN KEY ("role_id") REFERENCES "core"."role"("role_id") ON DELETE SET NULL`
- `access_change_audit_target_user_id_fkey: FOREIGN KEY ("target_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`

## `core.acl_restore_point`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `migration` (PK) | "text" | no |  |  |
| `table_name` (PK) | "text" | no |  |  |
| `grantee` (PK) | "text" | no |  |  |
| `privilege` (PK) | "text" | no |  |  |
| `change` | "text" | no |  |  |
| `recorded_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "acl_restore_point_change_check" CHECK (("change" = ANY (ARRAY['GRANTED'::"text", 'REVOKED'::"text"])))`
- `acl_restore_point_pkey: PRIMARY KEY ("migration", "table_name", "grantee", "privilege")`

## `core.app_user`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  |  |
| `email` | character varying | no |  |  |
| `display_name` | character varying | no |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `first_name` | "text" | yes |  |  |
| `last_name` | "text" | yes |  |  |
| `profile_image_path` | "text" | yes |  |  |
| `profile_image_updated_at` | timestamp with time zone | yes |  |  |
| `auth_user_id` | "uuid" | yes |  |  |
| `user_code` | "text" | no |  |  |
| `personal_email` | "text" | yes |  |  |
| `work_email` | "text" | yes |  |  |
| `phone` | "text" | yes |  |  |
| `address` | "text" | yes |  |  |
| `requested_by_user_id` | bigint | yes |  |  |
| `requested_at` | timestamp with time zone | yes |  |  |
| `created_by_user_id` | bigint | yes |  |  |
| `activated_at` | timestamp with time zone | yes |  |  |
| `expiry_date` | "date" | yes |  |  |
| `retired_at` | timestamp with time zone | yes |  |  |
| `last_login_at` | timestamp with time zone | yes |  |  |
| `last_logout_at` | timestamp with time zone | yes |  |  |

Constraints:
- `app_user_email_key: UNIQUE ("email")`
- `app_user_pkey: PRIMARY KEY ("user_id")`
- `uq_app_user_user_code: UNIQUE ("user_code")`
- `uq_app_user_user_org: UNIQUE ("user_id", "organization_id")`
- `app_user_auth_user_id_fkey: FOREIGN KEY ("auth_user_id") REFERENCES "auth"."users"("id") ON DELETE SET NULL`
- `app_user_created_by_user_id_fkey: FOREIGN KEY ("created_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `app_user_requested_by_user_id_fkey: FOREIGN KEY ("requested_by_user_id") REFERENCES "core"."app_user"("user_id")`
- `fk_user_organization: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`

## `core.application`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `application_id` (PK) | bigint | no |  |  |
| `parent_application_id` | bigint | yes |  |  |
| `application_code` | character varying | no |  |  |
| `application_name` | character varying | no |  |  |
| `application_description` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `logo_path` | "text" | yes |  |  |
| `logo_updated_at` | timestamp with time zone | yes |  |  |
| `watermark_path` | "text" | yes |  |  |
| `watermark_updated_at` | timestamp with time zone | yes |  |  |
| `route` | character varying(2000) | no |  |  |
| `display_order` | integer | no | 0 |  |
| `is_navigable` | boolean | no | true |  |

Constraints:
- `application_application_code_key: UNIQUE ("application_code")`
- `application_pkey: PRIMARY KEY ("application_id")`
- `fk_application_parent: FOREIGN KEY ("parent_application_id") REFERENCES "core"."application"("application_id")`

## `core.application_interface`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `interface_id` (PK) | bigint | no |  |  |
| `application_id` | bigint | no |  |  |
| `module_id` | bigint | no |  |  |
| `parent_interface_id` | bigint | yes |  |  |
| `interface_code` | character varying | no |  |  |
| `interface_name` | character varying | no |  |  |
| `interface_description` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `icon_path` | "text" | yes |  |  |
| `icon_updated_at` | timestamp with time zone | yes |  |  |
| `interface_type` | "text" | yes |  |  |
| `route` | "text" | yes |  |  |
| `component_key` | "text" | yes |  |  |
| `is_navigable` | boolean | no | true |  |
| `display_order` | integer | no | 0 |  |

Constraints:
- `CONSTRAINT "application_interface_route_length_ck" CHECK ((("route" IS NULL) OR ("char_length"("route") <= 2000)))`
- `application_interface_pkey: PRIMARY KEY ("interface_id")`
- `fk_application_interface_parent: FOREIGN KEY ("parent_interface_id") REFERENCES "core"."application_interface"("interface_id")`
- `fk_interface_application: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id")`
- `fk_interface_module: FOREIGN KEY ("module_id") REFERENCES "core"."application_module"("module_id")`

## `core.application_module`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `module_id` (PK) | bigint | no |  |  |
| `application_id` | bigint | no |  |  |
| `module_code` | character varying | no |  |  |
| `module_name` | character varying | no |  |  |
| `module_description` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `parent_module_id` | bigint | yes |  |  |
| `icon_path` | "text" | yes |  |  |
| `icon_updated_at` | timestamp with time zone | yes |  |  |
| `route` | character varying(2000) | yes |  |  |
| `display_order` | integer | no | 0 |  |
| `is_navigable` | boolean | no | true |  |

Constraints:
- `application_module_pkey: PRIMARY KEY ("module_id")`
- `fk_application_module_parent: FOREIGN KEY ("parent_module_id") REFERENCES "core"."application_module"("module_id")`
- `fk_module_application: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id")`

## `core.city`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `city_id` (PK) | bigint | no |  |  |
| `state_id` | bigint | no |  |  |
| `city_code` | character varying | no |  |  |
| `city_name` | character varying | no |  |  |
| `status` | boolean | no | true |  |

Constraints:
- `city_pkey: PRIMARY KEY ("city_id")`
- `fk_city_state: FOREIGN KEY ("state_id") REFERENCES "core"."state"("state_id")`

## `core.country`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `country_id` (PK) | bigint | no |  |  |
| `country_code` | character varying | no |  |  |
| `country_name` | character varying | no |  |  |
| `status` | boolean | no | true |  |
| `flag_image_path` | "text" | yes |  |  |
| `flag_image_updated_at` | timestamp with time zone | yes |  |  |

Constraints:
- `country_country_code_key: UNIQUE ("country_code")`
- `country_pkey: PRIMARY KEY ("country_id")`

## `core.event`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  |  |
| `actor_user_id` | bigint | no |  |  |
| `action` | "text" | no |  |  |
| `entity_table` | "text" | no |  |  |
| `entity_id` | "uuid" | no |  |  |
| `reason` | "text" | yes |  |  |
| `occurred_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `event_pkey: PRIMARY KEY ("id")`
- `fk_event_actor_user_id: FOREIGN KEY ("actor_user_id") REFERENCES "core"."app_user"("user_id")`
- `fk_event_organization_id: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`

## `core.impersonation_audit`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `impersonation_audit_id` (PK) | bigint | no |  |  |
| `session_id` | "uuid" | no | "gen_random_uuid"() |  |
| `initiator_user_id` | bigint | yes |  |  |
| `target_user_id` | bigint | yes |  |  |
| `organization_id` | bigint | no |  |  |
| `reason` | "text" | no |  |  |
| `effective_scope` | "jsonb" | no | '[]'::"jsonb" |  |
| `start_time` | timestamp with time zone | no | "now"() |  |
| `end_time` | timestamp with time zone | yes |  |  |
| `outcome` | "text" | no | 'STARTED'::"text" |  |
| `created_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "impersonation_audit_end_after_start" CHECK ((("end_time" IS NULL) OR ("end_time" >= "start_time")))`
- `CONSTRAINT "impersonation_audit_not_self" CHECK (("initiator_user_id" <> "target_user_id"))`
- `CONSTRAINT "impersonation_audit_outcome_check" CHECK (("outcome" = ANY (ARRAY['STARTED'::"text", 'ENDED'::"text", 'REVOKED'::"text", 'EXPIRED'::"text", 'ERROR'::"text"])))`
- `CONSTRAINT "impersonation_audit_reason_not_blank" CHECK (("length"("btrim"("reason")) > 0))`
- `impersonation_audit_pkey: PRIMARY KEY ("impersonation_audit_id")`
- `impersonation_audit_session_id_key: UNIQUE ("session_id")`
- `impersonation_audit_initiator_user_id_fkey: FOREIGN KEY ("initiator_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`
- `impersonation_audit_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `impersonation_audit_target_user_id_fkey: FOREIGN KEY ("target_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`

## `core.installation_state`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `singleton` (PK) | boolean | no | true |  |
| `setup_completed` | boolean | no | false |  |
| `completed_at` | timestamp with time zone | yes |  |  |
| `completed_by_user_id` | bigint | yes |  |  |

Constraints:
- `CONSTRAINT "installation_state_singleton" CHECK ("singleton")`
- `installation_state_pkey: PRIMARY KEY ("singleton")`
- `installation_state_completed_by_user_id_fkey: FOREIGN KEY ("completed_by_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`

## `core.organization`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_id` (PK) | bigint | no |  |  |
| `parent_organization_id` | bigint | yes |  |  |
| `organization_code` | character varying | no |  |  |
| `organization_name` | character varying | no |  |  |
| `organization_tax_id` | character varying | yes |  |  |
| `country_id` | bigint | no |  |  |
| `state_id` | bigint | no |  |  |
| `city_id` | bigint | no |  |  |
| `establishment_date` | "date" | yes |  |  |
| `currency_code` | character varying | yes |  |  |
| `currency_symbol` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `address` | character varying(2000) | yes |  |  |
| `logo_path` | "text" | yes |  |  |
| `primary_color` | character varying(20) | yes | '#14213D'::character varying |  |
| `secondary_color` | character varying(20) | yes | '#FFFFFF'::character varying |  |
| `accent_color` | character varying(20) | yes | '#2563EB'::character varying |  |
| `logo_updated_at` | timestamp with time zone | yes |  |  |
| `display_order` | integer | no |  |  |
| `organization_type` | "text" | yes | 'OPERATING_ENTITY'::"text" |  |
| `created_by` | bigint | yes |  |  |
| `updated_by` | bigint | yes |  |  |

Constraints:
- `CONSTRAINT "chk_organization_display_order_positive" CHECK (("display_order" > 0))`
- `CONSTRAINT "chk_organization_type" CHECK (("organization_type" = 'OPERATING_ENTITY'::"text"))`
- `organization_organization_code_key: UNIQUE ("organization_code")`
- `organization_pkey: PRIMARY KEY ("organization_id")`
- `fk_organization_city: FOREIGN KEY ("city_id") REFERENCES "core"."city"("city_id")`
- `fk_organization_country: FOREIGN KEY ("country_id") REFERENCES "core"."country"("country_id")`
- `fk_organization_parent: FOREIGN KEY ("parent_organization_id") REFERENCES "core"."organization"("organization_id")`
- `fk_organization_state: FOREIGN KEY ("state_id") REFERENCES "core"."state"("state_id")`
- `organization_created_by_fkey: FOREIGN KEY ("created_by") REFERENCES "core"."app_user"("user_id")`
- `organization_updated_by_fkey: FOREIGN KEY ("updated_by") REFERENCES "core"."app_user"("user_id")`

## `core.organization_application`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_application_id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `organization_id` | bigint | no |  |  |
| `application_id` | bigint | no |  |  |
| `status` | boolean | no | true |  |
| `provisioned_at` | timestamp with time zone | no | "now"() |  |
| `provisioned_by` | "uuid" | yes |  |  |
| `is_default` | boolean | no | false |  |
| `launch_settings` | "jsonb" | no | '{}'::"jsonb" |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | "uuid" | yes | "auth"."uid"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `updated_by` | "uuid" | yes | "auth"."uid"() |  |

Constraints:
- `organization_application_pkey: PRIMARY KEY ("organization_application_id")`
- `organization_application_unique: UNIQUE ("organization_id", "application_id")`
- `uq_organization_application_pair: UNIQUE ("organization_id", "application_id")`
- `organization_application_application_fk: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id") ON UPDATE RESTRICT ON DELETE RESTRICT`
- `organization_application_organization_fk: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id") ON UPDATE RESTRICT ON DELETE RESTRICT`

## `core.organization_location`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `organization_id` | bigint | no |  |  |
| `legal_entity_id` | "uuid" | no |  |  |
| `parent_location_id` | "uuid" | yes |  |  |
| `location_code` | "public"."citext" | no |  |  |
| `location_name` | "text" | no |  |  |
| `location_type` | "text" | no |  |  |
| `country_id` | bigint | no |  |  |
| `state_id` | bigint | no |  |  |
| `city_id` | bigint | no |  |  |
| `address_line1` | "text" | no |  |  |
| `status` | "text" | no | 'ACTIVE'::"text" |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | "uuid" | no |  |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `updated_by` | "uuid" | no |  |  |

Constraints:
- `organization_location_pkey: PRIMARY KEY ("id")`
- `fk_organization_location_city_id: FOREIGN KEY ("city_id") REFERENCES "core"."city"("city_id")`
- `fk_organization_location_country_id: FOREIGN KEY ("country_id") REFERENCES "core"."country"("country_id")`
- `fk_organization_location_legal_entity_id: FOREIGN KEY ("legal_entity_id") REFERENCES "mfin"."legal_entity"("id")`
- `fk_organization_location_organization_id: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `fk_organization_location_parent_location_id: FOREIGN KEY ("parent_location_id") REFERENCES "core"."organization_location"("id")`
- `fk_organization_location_state_id: FOREIGN KEY ("state_id") REFERENCES "core"."state"("state_id")`

## `core.organization_role`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_role_id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `organization_id` | bigint | no |  |  |
| `role_id` | bigint | no |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | "uuid" | yes | "auth"."uid"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `updated_by` | "uuid" | yes | "auth"."uid"() |  |

Constraints:
- `organization_role_pkey: PRIMARY KEY ("organization_role_id")`
- `organization_role_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id") ON DELETE CASCADE`
- `organization_role_role_id_fkey: FOREIGN KEY ("role_id") REFERENCES "core"."role"("role_id") ON DELETE CASCADE`

## `core.organization_theme_settings`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `organization_id` (PK) | bigint | no |  |  |
| `theme_id` | "uuid" | no |  |  |
| `updated_by` | bigint | yes |  |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `organization_theme_settings_pkey: PRIMARY KEY ("organization_id")`
- `organization_theme_settings_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `organization_theme_settings_theme_id_fkey: FOREIGN KEY ("theme_id") REFERENCES "core"."themes"("theme_id")`
- `organization_theme_settings_updated_by_fkey: FOREIGN KEY ("updated_by") REFERENCES "core"."app_user"("user_id")`

## `core.password_admin_audit`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `password_admin_audit_id` (PK) | bigint | no |  |  |
| `actor_user_id` | bigint | yes |  |  |
| `target_user_id` | bigint | yes |  |  |
| `action` | "text" | no |  |  |
| `created_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "password_admin_audit_action_check" CHECK (("action" = 'SET_TEMPORARY_PASSWORD'::"text"))`
- `password_admin_audit_pkey: PRIMARY KEY ("password_admin_audit_id")`
- `password_admin_audit_actor_user_id_fkey: FOREIGN KEY ("actor_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`
- `password_admin_audit_target_user_id_fkey: FOREIGN KEY ("target_user_id") REFERENCES "core"."app_user"("user_id") ON DELETE SET NULL`

## `core.privilege`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `privilege_id` (PK) | bigint | no |  |  |
| `privilege_code` | character varying | no |  |  |
| `privilege_name` | character varying | no |  |  |
| `privilege_description` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `privilege_pkey: PRIMARY KEY ("privilege_id")`
- `privilege_privilege_code_key: UNIQUE ("privilege_code")`

## `core.role`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `role_id` (PK) | bigint | no |  |  |
| `parent_role_id` | bigint | yes |  |  |
| `role_code` | character varying | no |  |  |
| `role_name` | character varying | no |  |  |
| `role_description` | character varying | yes |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `organization_id` | bigint | yes |  |  |
| `application_id` | bigint | no |  |  |
| `created_by` | bigint | yes |  |  |
| `updated_by` | bigint | yes |  |  |

Constraints:
- `role_pkey: PRIMARY KEY ("role_id")`
- `role_role_code_key: UNIQUE ("role_code")`
- `fk_role_parent: FOREIGN KEY ("parent_role_id") REFERENCES "core"."role"("role_id")`
- `role_application_fk: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id") ON UPDATE RESTRICT ON DELETE RESTRICT`
- `role_created_by_fkey: FOREIGN KEY ("created_by") REFERENCES "core"."app_user"("user_id")`
- `role_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `role_updated_by_fkey: FOREIGN KEY ("updated_by") REFERENCES "core"."app_user"("user_id")`

## `core.role_application`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `role_application_id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `role_id` | bigint | no |  |  |
| `application_id` | bigint | no |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | "uuid" | yes | "auth"."uid"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `updated_by` | "uuid" | yes | "auth"."uid"() |  |

Constraints:
- `role_application_pkey: PRIMARY KEY ("role_application_id")`
- `role_application_application_id_fkey: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id") ON DELETE CASCADE`
- `role_application_role_id_fkey: FOREIGN KEY ("role_id") REFERENCES "core"."role"("role_id") ON DELETE CASCADE`

## `core.role_interface_privilege`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `role_interface_privilege_id` (PK) | bigint | no |  |  |
| `role_id` | bigint | no |  |  |
| `interface_id` | bigint | no |  |  |
| `privilege_id` | bigint | no |  |  |
| `effect` | character varying | no | 'ALLOW'::character varying |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | bigint | yes |  |  |
| `updated_by` | bigint | yes |  |  |

Constraints:
- `CONSTRAINT "role_interface_privilege_effect_check" CHECK ((("effect")::"text" = ANY ((ARRAY['ALLOW'::character varying, 'DENY'::character varying])::"text"[])))`
- `role_interface_privilege_pkey: PRIMARY KEY ("role_interface_privilege_id")`
- `role_interface_privilege_role_interface_privilege_key: UNIQUE ("role_id", "interface_id", "privilege_id")`
- `fk_rip_interface: FOREIGN KEY ("interface_id") REFERENCES "core"."application_interface"("interface_id")`
- `fk_rip_privilege: FOREIGN KEY ("privilege_id") REFERENCES "core"."privilege"("privilege_id")`
- `fk_rip_role: FOREIGN KEY ("role_id") REFERENCES "core"."role"("role_id")`
- `role_interface_privilege_created_by_fkey: FOREIGN KEY ("created_by") REFERENCES "core"."app_user"("user_id")`
- `role_interface_privilege_updated_by_fkey: FOREIGN KEY ("updated_by") REFERENCES "core"."app_user"("user_id")`

## `core.state`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `state_id` (PK) | bigint | no |  |  |
| `country_id` | bigint | no |  |  |
| `state_code` | character varying | no |  |  |
| `state_name` | character varying | no |  |  |
| `status` | boolean | no | true |  |

Constraints:
- `state_pkey: PRIMARY KEY ("state_id")`
- `fk_state_country: FOREIGN KEY ("country_id") REFERENCES "core"."country"("country_id")`

## `core.themes`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `theme_id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `organization_id` | bigint | yes |  |  |
| `theme_code` | "text" | no |  |  |
| `theme_name` | "text" | no |  |  |
| `description` | "text" | yes |  |  |
| `theme_mode` | "text" | no | 'dark'::"text" |  |
| `sidebar_background` | "core"."hex_color" | no |  |  |
| `sidebar_hover` | "core"."hex_color" | no |  |  |
| `sidebar_selected` | "core"."hex_color" | no |  |  |
| `page_background` | "core"."hex_color" | no |  |  |
| `surface_background` | "core"."hex_color" | no |  |  |
| `elevated_surface` | "core"."hex_color" | no |  |  |
| `table_header` | "core"."hex_color" | no |  |  |
| `border_color` | "core"."hex_color" | no |  |  |
| `primary_color` | "core"."hex_color" | no |  |  |
| `primary_hover` | "core"."hex_color" | no |  |  |
| `primary_active` | "core"."hex_color" | no |  |  |
| `focus_ring` | "core"."hex_color" | no |  |  |
| `text_primary` | "core"."hex_color" | no |  |  |
| `text_secondary` | "core"."hex_color" | no |  |  |
| `danger_color` | "core"."hex_color" | no |  |  |
| `is_system` | boolean | no | false |  |
| `is_active` | boolean | no | true |  |
| `created_by` | bigint | yes |  |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "themes_system_has_no_org" CHECK (("is_system" = ("organization_id" IS NULL)))`
- `CONSTRAINT "themes_theme_mode_check" CHECK (("theme_mode" = ANY (ARRAY['dark'::"text", 'light'::"text"])))`
- `themes_pkey: PRIMARY KEY ("theme_id")`
- `themes_created_by_fkey: FOREIGN KEY ("created_by") REFERENCES "core"."app_user"("user_id")`
- `themes_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`

## `core.user_context`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_id` (PK) | bigint | no |  |  |
| `active_organization_id` | bigint | yes |  |  |
| `active_application_id` | bigint | yes |  |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `user_context_pkey: PRIMARY KEY ("user_id")`
- `user_context_active_application_id_fkey: FOREIGN KEY ("active_application_id") REFERENCES "core"."application"("application_id") ON DELETE RESTRICT`
- `user_context_active_organization_id_fkey: FOREIGN KEY ("active_organization_id") REFERENCES "core"."organization"("organization_id") ON DELETE RESTRICT`
- `user_context_user_id_fkey: FOREIGN KEY ("user_id") REFERENCES "core"."app_user"("user_id") ON DELETE CASCADE`

## `core.user_login_session`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_login_session_id` (PK) | bigint | no |  |  |
| `app_user_id` | bigint | no |  |  |
| `organization_id` | bigint | yes |  |  |
| `application_id` | bigint | yes |  |  |
| `session_id` | "text" | no |  |  |
| `login_at` | timestamp with time zone | no | "now"() |  |
| `logout_at` | timestamp with time zone | yes |  |  |
| `last_activity_at` | timestamp with time zone | no | "now"() |  |
| `ip_address` | "text" | yes |  |  |
| `user_agent` | "text" | yes |  |  |
| `event_type` | "text" | no | 'LOGIN'::"text" |  |
| `created_at` | timestamp with time zone | no | "now"() |  |

Constraints:
- `CONSTRAINT "chk_user_login_session_event_type" CHECK (("event_type" = ANY (ARRAY['LOGIN'::"text", 'LOGOUT'::"text", 'ACTIVITY'::"text", 'SWITCH_ORGANIZATION'::"text", 'SWITCH_APPLICATION'::"text"])))`
- `CONSTRAINT "chk_user_login_session_logout_after_login" CHECK ((("logout_at" IS NULL) OR ("logout_at" >= "login_at")))`
- `user_login_session_pkey: PRIMARY KEY ("user_login_session_id")`
- `user_login_session_app_user_id_fkey: FOREIGN KEY ("app_user_id") REFERENCES "core"."app_user"("user_id")`
- `user_login_session_application_id_fkey: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id")`
- `user_login_session_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`

## `core.user_organization`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_organization_id` (PK) | "uuid" | no | "gen_random_uuid"() |  |
| `user_id` | bigint | no |  |  |
| `organization_id` | bigint | no |  |  |
| `status` | boolean | no | true |  |
| `is_primary` | boolean | no | false |  |
| `assigned_at` | timestamp with time zone | no | "now"() |  |
| `assigned_by` | "uuid" | yes | "auth"."uid"() |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `created_by` | "uuid" | yes | "auth"."uid"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `updated_by` | "uuid" | yes | "auth"."uid"() |  |

Constraints:
- `user_organization_pkey: PRIMARY KEY ("user_organization_id")`
- `user_organization_organization_id_fkey: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id") ON DELETE RESTRICT`
- `user_organization_user_id_fkey: FOREIGN KEY ("user_id") REFERENCES "core"."app_user"("user_id") ON DELETE CASCADE`

## `core.user_role`

Source: live-structure-snapshot · RLS enabled: yes

| Column | Type | Null | Default | References |
|---|---|---|---|---|
| `user_role_id` (PK) | bigint | no |  |  |
| `organization_id` | bigint | no |  |  |
| `application_id` | bigint | no |  |  |
| `module_id` | bigint | no |  |  |
| `interface_id` | bigint | no |  |  |
| `user_id` | bigint | no |  |  |
| `role_id` | bigint | no |  |  |
| `status` | boolean | no | true |  |
| `created_at` | timestamp with time zone | no | "now"() |  |
| `updated_at` | timestamp with time zone | no | "now"() |  |
| `assigned_by` | bigint | yes |  |  |
| `assigned_at` | timestamp with time zone | yes |  |  |
| `activated_at` | timestamp with time zone | yes |  |  |
| `deactivated_at` | timestamp with time zone | yes |  |  |

Constraints:
- `user_role_pkey: PRIMARY KEY ("user_role_id")`
- `fk_user_role_application: FOREIGN KEY ("application_id") REFERENCES "core"."application"("application_id")`
- `fk_user_role_interface: FOREIGN KEY ("interface_id") REFERENCES "core"."application_interface"("interface_id")`
- `fk_user_role_module: FOREIGN KEY ("module_id") REFERENCES "core"."application_module"("module_id")`
- `fk_user_role_organization: FOREIGN KEY ("organization_id") REFERENCES "core"."organization"("organization_id")`
- `fk_user_role_role: FOREIGN KEY ("role_id") REFERENCES "core"."role"("role_id")`
- `fk_user_role_user: FOREIGN KEY ("user_id") REFERENCES "core"."app_user"("user_id") ON DELETE CASCADE`
- `fk_user_role_user_org: FOREIGN KEY ("user_id", "organization_id") REFERENCES "core"."app_user"("user_id", "organization_id") ON UPDATE CASCADE ON DELETE CASCADE`
- `user_role_assigned_by_fkey: FOREIGN KEY ("assigned_by") REFERENCES "core"."app_user"("user_id")`
