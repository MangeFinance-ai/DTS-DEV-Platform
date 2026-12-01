# RPC and function catalog — DTS-DEV-Platform (generated)

Neither source proves a function is live in DEV: check before wiring. Identity and organization come from the session, never from arguments.

| Function | Arguments | Returns | Privileges | Source |
|---|---|---|---|---|
| `admin.fn_actor_display_names` | p_auth_user_ids uuid[] | table(auth_user_id uuid, display_name text, email text) |  | migration |
| `admin.fn_admin_guard_app_error_code_prefix` |  | trigger |  | proposal |
| `admin.fn_administration_employee_directory` | p_platform_wide boolean default false | table(employee_id uuid, employee_number text, auth_user_id u | READ | migration |
| `admin.fn_all_active_interfaces_as_grants` | "p_organization_id" bigint | TABLE("interface_id" bigint, "privilege_id" bigint) | CREATE, DELETE, READ, UPDATE | migration |
| `admin.fn_app_raise` | p_error_code text, p_context jsonb default '{}'::jsonb | void |  | proposal |
| `admin.fn_app_user_code_immutable` |  | trigger |  | migration |
| `admin.fn_approve_user_creation_request` | p_request_id bigint | admin.user_creation_request |  | migration |
| `admin.fn_assert_identity_pair` |  | trigger |  | migration |
| `admin.fn_assign_access` | p_auth_user_ids uuid[], p_organization_ids bigint[], p_role_id bigint | jsonb | CREATE | migration |
| `admin.fn_auth_account_usable` | p_auth_user_id uuid | boolean |  | migration |
| `admin.fn_auth_user_is_active` | p_auth_user_id uuid | boolean |  | migration |
| `admin.fn_authorized_organizations` |  | table(organization_id bigint, parent_organization_id bigint, | READ | migration |
| `admin.fn_auto_provision_admin_for_interface` |  | trigger | FULL_ACCESS | migration |
| `admin.fn_block_obsolete_mfinadmin_assignment` |  | trigger |  | migration |
| `admin.fn_bootstrap_child_org_admin` | p_organization_id bigint, p_target_auth_user_id uuid, p_role_id bigint | jsonb |  | migration |
| `admin.fn_bootstrap_register_administrator` | p_auth_user_id uuid, p_email text, p_organization_id bigint, p_organization_code text, p_organization_name text, p_country_id bigint, p_stat | jsonb | FULL_ACCESS | migration |
| `admin.fn_bulk_selection_check` | p_ids uuid[], p_max integer | integer |  | migration, proposal |
| `admin.fn_caller_organization_id` |  | bigint |  | migration |
| `admin.fn_caller_user_id` |  | bigint |  | migration |
| `admin.fn_can_access_organization` | p_organization_id bigint | boolean | READ | migration |
| `admin.fn_can_create_role` | "p_organization_id" bigint, "p_application_id" bigint | boolean | CREATE | migration |
| `admin.fn_can_hard_delete_role` | p_role_id bigint | jsonb |  | migration |
| `admin.fn_can_manage_role` | "p_role_id" bigint, "p_privilege_code" "text" | boolean |  | migration |
| `admin.fn_can_manage_role_interface_privilege` | "p_role_id" bigint, "p_privilege_code" "text" | boolean |  | migration |
| `admin.fn_can_manage_user_organization` | "p_organization_id" bigint, "p_privilege_code" "text" | boolean | CREATE | migration |
| `admin.fn_can_reset_user_credentials` | p_target_auth_user_id uuid | boolean | UPDATE | migration |
| `admin.fn_can_view_app_user` | p_target_user_id bigint, p_target_primary_organization_id bigint, p_interface_codes text[] | boolean | READ | migration |
| `admin.fn_can_view_role` | p_role_id bigint | boolean |  | migration |
| `admin.fn_can_view_role_row` | "p_role_id" bigint, "p_role_code" "text", "p_organization_id" bigint, "p_status" boolean | boolean |  | migration |
| `admin.fn_cancel_invitations_for_inactive_user` |  | trigger |  | migration |
| `admin.fn_cleanup_membership_access` |  | trigger | DELETE, UPDATE | migration |
| `admin.fn_complete_organization_onboarding` | p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_ti | jsonb | FULL_ACCESS | migration |
| `admin.fn_complete_organization_setup` | p_payload jsonb | jsonb |  | migration |
| `admin.fn_create_app_user_profile` | p_auth_user_id uuid, p_organization_id bigint, p_email text, p_display_name text, p_first_name text DEFAULT NULL::text, p_last_name text DEF | jsonb | CREATE | migration |
| `admin.fn_create_descendant_organization` | p_parent_organization_id bigint, p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_ | jsonb | CREATE | migration |
| `admin.fn_create_login_profile` | p_auth_user_id uuid, p_organization_id bigint, p_login_email text, p_invitation_email text, p_work_email text, p_display_name text, p_first_ | bigint |  | migration |
| `admin.fn_create_role_and_assign` | p_organization_id bigint, p_application_id bigint, p_role_code text, p_role_name text, p_role_description text, p_grants jsonb, p_auth_user_ | jsonb | CREATE, DELETE, FULL_ACCESS, READ, UPDATE | migration |
| `admin.fn_create_tenant_organization` | p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_ti | bigint |  | migration |
| `admin.fn_current_identity_and_access` | p_organization_id bigint default null | jsonb |  | migration |
| `admin.fn_current_user_role_codes` |  | table(application_id bigint, role_code text) |  | migration |
| `admin.fn_delete_organization_cascade` | p_organization_id bigint, p_confirmation text, p_reason text | jsonb | DELETE | migration, proposal |
| `admin.fn_disable_role_for_organization` | p_organization_id bigint, p_role_id bigint | jsonb |  | migration |
| `admin.fn_display_name_for` | p_auth_user_id uuid, p_organization_id bigint default null | text |  | migration |
| `admin.fn_effective_interface_privileges` | p_auth_user_id uuid, p_organization_id bigint | table(interface_id bigint, privilege_id bigint) | CREATE, DELETE, FULL_ACCESS, READ, UPDATE | migration |
| `admin.fn_effective_organization_application` | p_organization_id bigint, p_application_id bigint | boolean |  | migration |
| `admin.fn_employee_status_permits_access` | p_status text | boolean |  | migration |
| `admin.fn_enable_role_for_organization` | p_organization_id bigint, p_role_id bigint | jsonb |  | migration |
| `admin.fn_end_impersonation_session` | p_session_id uuid, p_outcome text DEFAULT 'ENDED'::text | void |  | migration |
| `admin.fn_enforce_organization_root_invariant` |  | trigger |  | migration |
| `admin.fn_ensure_organization_application` | p_organization_id bigint, p_application_id bigint | void |  | migration |
| `admin.fn_full_access_expansion_codes` |  | text[] | FULL_ACCESS | migration |
| `admin.fn_global_admin_principal` | p_auth_user_id uuid | boolean |  | migration |
| `admin.fn_grant_application_admin_access` | p_organization_id bigint, p_application_id bigint | jsonb |  | migration |
| `admin.fn_grant_application_admin_access_core` | p_organization_id bigint, p_application_id bigint | jsonb |  | migration |
| `admin.fn_hard_delete_role` | p_role_id bigint, p_confirmation text | jsonb | DELETE | migration |
| `admin.fn_has_any_interface_privilege` | p_interface_codes text[], p_privilege_code text default 'READ' | boolean |  | migration |
| `admin.fn_has_interface_privilege_in_org` | p_organization_id bigint, p_interface_codes text[], p_privilege_code text default 'READ'::text | boolean |  | migration |
| `admin.fn_has_interface_privilege_in_org_or_ancestor` | p_organization_id bigint, p_interface_codes text[], p_privilege_code text default 'READ' | boolean |  | migration |
| `admin.fn_impersonation_audit_for_session` | p_session_id uuid | table (impersonation_audit_id bigint, session_id uuid, initi |  | migration |
| `admin.fn_impersonation_scope` | p_admin_auth_user_id uuid, p_target_auth_user_id uuid, p_organization_id bigint | jsonb |  | migration |
| `admin.fn_integration_list` | p_organization_id bigint | jsonb | READ | proposal |
| `admin.fn_integration_oauth_begin` | p_state_hash text, p_organization_id bigint, p_provider_code text, p_auth_user_id uuid, p_code_verifier text, p_return_origin text | void |  | proposal |
| `admin.fn_integration_oauth_take` | p_state_hash text | jsonb |  | proposal |
| `admin.fn_integration_record_check` | p_organization_id bigint, p_provider_code text, p_check_ok boolean, p_check_message text, p_config_patch jsonb | boolean |  | proposal |
| `admin.fn_integration_remove` | p_organization_id bigint, p_provider_code text | boolean |  | proposal |
| `admin.fn_integration_rotate_secret` | p_organization_id bigint, p_provider_code text, p_secret text | boolean |  | proposal |
| `admin.fn_integration_secret` | p_organization_id bigint, p_provider_code text | text |  | proposal |
| `admin.fn_integration_store` | p_organization_id bigint, p_provider_code text, p_config jsonb, p_secret text, p_secret_hint text, p_connected_by uuid, p_check_ok boolean,  | void |  | proposal |
| `admin.fn_is_active_app_user` |  | boolean |  | migration |
| `admin.fn_is_confirmed_administrator` |  | boolean |  | migration |
| `admin.fn_is_confirmed_administrator_at_provider_root` |  | boolean |  | migration |
| `admin.fn_is_confirmed_administrator_in_org` | "p_organization_id" bigint | boolean |  | migration |
| `admin.fn_is_organization_effectively_active` | p_organization_id bigint | boolean |  | migration |
| `admin.fn_is_platform_protected_role` | p_role_id bigint | boolean |  | migration |
| `admin.fn_is_valid_role_interface` | p_role_id bigint, p_interface_id bigint | boolean |  | migration |
| `admin.fn_is_valid_user_organization` | p_auth_user_id uuid, p_organization_id bigint | boolean |  | migration |
| `admin.fn_is_valid_user_role_assignment` | p_auth_user_id uuid, p_role_id bigint, p_organization_id bigint, p_application_id bigint, p_module_id bigint, p_interface_id bigint | boolean |  | migration |
| `admin.fn_legacy_user_id_for` | p_auth_user_id uuid | bigint |  | migration |
| `admin.fn_mark_notifications_read` | p_ids bigint[] default null | int |  | proposal |
| `admin.fn_may_impersonate_in_org` | p_auth_user_id uuid, p_organization_id bigint | boolean |  | migration |
| `admin.fn_move_organization_sibling` | p_organization_id bigint, p_direction text | jsonb | UPDATE | migration |
| `admin.fn_my_notification_unread_count` |  | int |  | proposal |
| `admin.fn_my_notifications` | p_limit int default 20, p_before timestamptz default null | table ( notification_id bigint, organization_id bigint, appl |  | proposal |
| `admin.fn_notify` | p_user uuid, p_org bigint, p_app text, p_category text, p_title text, p_body text, p_route text, p_source_table text, p_source_id text | bigint |  | proposal |
| `admin.fn_onboard_organization` | p_parent_organization_id bigint, p_organization_code text, p_organization_name text, p_organization_type text DEFAULT 'OPERATING_ENTITY'::te | jsonb |  | migration |
| `admin.fn_org_admin_active_admins` | p_organization_id bigint default null | table(auth_user_id uuid, organization_id bigint) |  | migration |
| `admin.fn_org_admin_apply` | p_role_id bigint default null, p_interface_id bigint default null, p_privilege_id bigint default null, p_organization_id bigint default null | jsonb |  | migration |
| `admin.fn_org_admin_apply_soft` | p_role_id bigint default null, p_interface_id bigint default null, p_privilege_id bigint default null, p_organization_id bigint default null | void |  | migration |
| `admin.fn_org_admin_covered_interfaces` | p_role_id bigint default null | table(role_id bigint, interface_id bigint, application_id bi |  | migration |
| `admin.fn_org_admin_excluded_interfaces` |  | text[] |  | migration |
| `admin.fn_org_admin_excluded_role_codes` |  | text[] |  | migration |
| `admin.fn_org_admin_is_protected_code` | p_role_code text, p_application_id bigint | boolean |  | migration |
| `admin.fn_org_admin_lock_check_application` | p_application bigint, p_old_code text | void |  | migration |
| `admin.fn_org_admin_lock_check_grant` | p_role bigint, p_interface bigint, p_privilege bigint | void |  | migration |
| `admin.fn_org_admin_lock_check_org_role` | p_org bigint, p_role bigint | void |  | migration |
| `admin.fn_org_admin_lock_check_role` | p_role bigint, p_code text, p_application bigint, p_organization bigint | void |  | migration |
| `admin.fn_org_admin_lock_check_role_application` | p_role bigint, p_application bigint | void |  | migration |
| `admin.fn_org_admin_lock_check_user_role` | p_user uuid, p_org bigint, p_role bigint, p_interface bigint | void |  | migration |
| `admin.fn_org_admin_lock_fail` | p_detail text | void |  | migration |
| `admin.fn_org_admin_lock_trg_application` |  | trigger |  | migration |
| `admin.fn_org_admin_lock_trg_grant` |  | trigger |  | migration |
| `admin.fn_org_admin_lock_trg_org_role` |  | trigger |  | migration |
| `admin.fn_org_admin_lock_trg_role` |  | trigger |  | migration |
| `admin.fn_org_admin_lock_trg_role_application` |  | trigger |  | migration |
| `admin.fn_org_admin_lock_trg_user_role` |  | trigger |  | migration |
| `admin.fn_org_admin_privilege_ids` |  | table(privilege_id bigint) | FULL_ACCESS | migration |
| `admin.fn_org_admin_protected_roles` |  | table(role_id bigint, role_code text, application_id bigint, |  | migration |
| `admin.fn_org_admin_target_grants` | p_role_id bigint default null, p_interface_id bigint default null, p_privilege_id bigint default null | table(role_id bigint, interface_id bigint, privilege_id bigi |  | migration |
| `admin.fn_org_admin_trg_application` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_interface` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_org_application` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_privilege` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_role` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_user_organization` |  | trigger |  | migration |
| `admin.fn_org_admin_trg_user_role` |  | trigger |  | migration |
| `admin.fn_org_admin_who` | p_role_id bigint default null, p_organization_id bigint default null | table(auth_user_id uuid, organization_id bigint, role_id big |  | migration |
| `admin.fn_organization_deletion_impact` | p_organization_id bigint | jsonb |  | migration |
| `admin.fn_organization_has_no_role_holders` | p_organization_id bigint | boolean |  | migration |
| `admin.fn_organization_integration_drop_secret` |  | trigger |  | proposal |
| `admin.fn_organization_people` | p_organization_id bigint | table(auth_user_id uuid, employee_id uuid, employee_number t | READ | migration |
| `admin.fn_organization_prevent_cycle` |  | trigger |  | migration |
| `admin.fn_organization_status_impact` | p_organization_id bigint | jsonb |  | migration |
| `admin.fn_platform_initialized` |  | boolean |  | migration |
| `admin.fn_platform_root_organization_picker` |  | TABLE(organization_id bigint, organization_name character va |  | migration |
| `admin.fn_pre_request_guard` |  | void |  | migration |
| `admin.fn_preview_organization_deletion` | p_organization_id bigint | jsonb |  | migration |
| `admin.fn_principal_can_access_organization` | p_auth_user_id uuid, p_organization_id bigint | boolean |  | migration |
| `admin.fn_protect_fallback_theme` |  | trigger |  | migration |
| `admin.fn_protect_organization_application_scope` |  | trigger |  | migration |
| `admin.fn_protect_organization_hierarchy` |  | trigger | UPDATE | migration |
| `admin.fn_protect_role_scope` |  | trigger | UPDATE | migration |
| `admin.fn_protect_user_organization` |  | trigger | UPDATE | migration |
| `admin.fn_provider_create_organization` | p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_ti | jsonb |  | migration |
| `admin.fn_provider_organization_id` |  | bigint |  | migration |
| `admin.fn_provision_app_user_from_request` | p_request_id bigint, p_auth_user_id uuid | jsonb |  | migration |
| `admin.fn_provision_employee_from_request` | p_request_id bigint, p_auth_user_id uuid | jsonb |  | migration |
| `admin.fn_provision_organization` | p_parent_organization_id bigint, p_organization_code text, p_organization_name text, p_organization_type text default 'OPERATING_ENTITY'::te | jsonb |  | migration |
| `admin.fn_provisioning_diagnostics` | p_auth_user_id uuid, p_organization_id bigint DEFAULT NULL::bigint | jsonb |  | migration |
| `admin.fn_record_activity_ping` | p_session_id text, p_organization_id bigint, p_application_id bigint | void |  | migration |
| `admin.fn_record_app_error_log` | p_correlation_id uuid, p_error_code text, p_client_context jsonb default '{}'::jsonb | void |  | proposal |
| `admin.fn_record_auth_cleanup_result` | p_manifest_id bigint, p_results jsonb | void |  | migration |
| `admin.fn_record_login_event` | p_session_id text, p_organization_id bigint, p_application_id bigint | app_audit.user_login_session |  | migration |
| `admin.fn_record_logout_event` | p_session_id text | void |  | migration |
| `admin.fn_reject_user_creation_request` | p_request_id bigint, p_reason text | admin.user_creation_request |  | migration |
| `admin.fn_remove_access` | p_auth_user_id uuid, p_organization_id bigint, p_role_id bigint | jsonb |  | migration |
| `admin.fn_request_organization_deletion` | p_organization_id bigint, p_confirmation text, p_reason text, p_force_cascade_with_business_data boolean default false | jsonb |  | migration |
| `admin.fn_retire_app_user` | p_user_id bigint | jsonb | DELETE | migration |
| `admin.fn_retire_role` | p_role_id bigint, p_confirmation text | jsonb | DELETE | migration |
| `admin.fn_role_assignable_in` | p_role_id bigint, p_organization_id bigint | boolean |  | migration |
| `admin.fn_role_directory` |  | table ( role_id bigint, role_code text, role_name text, role | CREATE, DELETE, READ, UPDATE | migration |
| `admin.fn_role_grants_scope_ok` | p_role_id bigint | boolean | UPDATE | migration |
| `admin.fn_role_retirement_preview` | p_role_id bigint | jsonb | DELETE | migration |
| `admin.fn_role_within_caller_authority` | p_role_id bigint, p_organization_id bigint | boolean | CREATE, DELETE, FULL_ACCESS, READ, UPDATE | migration |
| `admin.fn_root_organization_owner_contacts` |  | TABLE(organization_id bigint, organization_name text, organi |  | migration |
| `admin.fn_save_organization_application` | p_organization_application_id uuid, p_organization_id bigint, p_application_id bigint, p_status boolean, p_is_default boolean, p_provisioned | setof admin.organization_application |  | migration |
| `admin.fn_save_role_grants` | p_role_id bigint, p_insert jsonb, p_delete_ids bigint[] | jsonb | CREATE, DELETE, FULL_ACCESS, READ, UPDATE | migration |
| `admin.fn_session_account_usable` |  | boolean |  | migration |
| `admin.fn_session_must_change_password` |  | boolean |  | migration |
| `admin.fn_set_organization_logo` | p_organization_id bigint, p_logo_path text | jsonb | UPDATE | migration, proposal |
| `admin.fn_set_organization_owner_designation` | p_organization_id bigint, p_auth_user_id uuid, p_status boolean | admin.organization_owner_designation | CREATE, UPDATE | migration |
| `admin.fn_set_organization_status` | p_organization_id bigint, p_status boolean, p_reason text DEFAULT NULL::text | jsonb |  | migration |
| `admin.fn_set_role_org_assignable` | p_role_id bigint, p_assignable boolean | void |  | migration |
| `admin.fn_set_user_organization_membership_status` | p_auth_user_id uuid, p_organization_id bigint, p_status boolean | void | CREATE, UPDATE | migration |
| `admin.fn_set_user_role_assignment_status` | p_auth_user_id uuid, p_organization_id bigint, p_role_id bigint, p_status boolean | void | UPDATE | migration |
| `admin.fn_signup_register_user` | p_auth_user_id uuid, p_email text, p_first_name text, p_last_name text | bigint |  | migration |
| `admin.fn_stamp_org_theme_settings_audit` |  | trigger |  | migration |
| `admin.fn_stamp_theme_audit` |  | trigger |  | migration |
| `admin.fn_start_impersonation_session` | p_target_auth_user_id uuid, p_organization_id bigint, p_reason text | uuid |  | migration |
| `admin.fn_submit_user_creation_request` | p_requested_organization_id bigint, p_requested_application_id bigint, p_requested_role_id bigint, p_first_name text, p_last_name text, p_di | admin.user_creation_request | CREATE | migration |
| `admin.fn_submit_user_creation_request_with_assignments` | p_first_name text, p_last_name text, p_display_name text, p_personal_email text, p_work_email text, p_phone text, p_address text, p_manager_ | admin.user_creation_request | CREATE | migration |
| `admin.fn_switch_application` | p_application_id bigint | void |  | migration |
| `admin.fn_switch_organization` | p_organization_id bigint | void |  | migration |
| `admin.fn_sync_employee_auth_user_id` |  | trigger |  | migration |
| `admin.fn_sync_global_role_enablement` | p_role_id bigint | integer |  | migration |
| `admin.fn_sync_role_holders` | p_role_id bigint | jsonb | UPDATE | migration |
| `admin.fn_tenant_root_organization_id` | p_organization_id bigint | bigint |  | migration |
| `admin.fn_trg_sync_global_role` |  | trigger |  | migration |
| `admin.fn_trg_sync_global_roles_for_application` |  | trigger |  | migration |
| `admin.fn_update_own_profile` | p_first_name text, p_last_name text, p_display_name text, p_profile_image_path text, p_profile_image_updated_at timestamp with time zone | void |  | migration |
| `admin.fn_user_creation_request_record_status_history` |  | trigger |  | migration |
| `admin.fn_user_creation_request_touch_updated_at` |  | trigger |  | migration |
| `admin.fn_user_holds_admin_role` | p_auth_user_id uuid | boolean |  | migration |
| `admin.fn_validate_theme_assignment` |  | trigger |  | migration |
| `admin.fn_validate_user_role_assignment` |  | trigger |  | migration |
| `core.current_active_organization_id` |  | bigint |  | live-structure-snapshot |
| `core.current_user_id` |  | bigint |  | live-structure-snapshot |
| `core.fn_app_user_code_immutable` |  | "trigger" |  | live-structure-snapshot |
| `core.fn_approve_user_creation_request` | "p_request_id" bigint | "admin"."user_creation_request" |  | live-structure-snapshot |
| `core.fn_assign_access` | "p_user_ids" bigint[], "p_organization_ids" bigint[], "p_role_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_auto_provision_admin_for_interface` |  | "trigger" | FULL_ACCESS | live-structure-snapshot |
| `core.fn_bootstrap_register_administrator` | "p_auth_user_id" "uuid", "p_email" "text", "p_organization_id" bigint, "p_organization_code" "text", "p_organization_name" "text", "p_countr | "jsonb" | FULL_ACCESS | live-structure-snapshot |
| `core.fn_caller_organization_id` |  | bigint |  | live-structure-snapshot |
| `core.fn_caller_user_id` |  | bigint |  | live-structure-snapshot |
| `core.fn_can_view_app_user` | "p_target_user_id" bigint, "p_target_primary_organization_id" bigint, "p_interface_codes" "text"[] | boolean | READ | live-structure-snapshot |
| `core.fn_create_role_and_assign` | "p_role_code" "text", "p_role_name" "text", "p_role_description" "text", "p_grants" "jsonb", "p_user_ids" bigint[], "p_organization_ids" big | "jsonb" | CREATE | live-structure-snapshot |
| `core.fn_current_user_role_codes` |  | TABLE("application_id" bigint, "role_code" "text") |  | live-structure-snapshot |
| `core.fn_effective_interface_privileges` | "p_user_id" bigint, "p_organization_id" bigint | TABLE("interface_id" bigint, "privilege_id" bigint) | CREATE, DELETE, FULL_ACCESS, READ, UPDATE | live-structure-snapshot |
| `core.fn_end_impersonation_session` | "p_session_id" "uuid", "p_outcome" "text" DEFAULT 'ENDED'::"text" | "void" |  | live-structure-snapshot |
| `core.fn_has_any_interface_privilege` | "p_interface_codes" "text"[], "p_privilege_code" "text" DEFAULT 'READ'::"text" | boolean |  | live-structure-snapshot |
| `core.fn_has_interface_privilege_in_org` | "p_organization_id" bigint, "p_interface_codes" "text"[], "p_privilege_code" "text" DEFAULT 'READ'::"text" | boolean |  | live-structure-snapshot |
| `core.fn_impersonation_scope` | "p_admin_user_id" bigint, "p_target_user_id" bigint, "p_organization_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_is_active_app_user` |  | boolean |  | live-structure-snapshot |
| `core.fn_is_confirmed_administrator` |  | boolean |  | live-structure-snapshot |
| `core.fn_move_organization_sibling` | "p_organization_id" bigint, "p_direction" "text" | "jsonb" | UPDATE | live-structure-snapshot |
| `core.fn_organization_prevent_cycle` |  | "trigger" |  | live-structure-snapshot |
| `core.fn_platform_initialized` |  | boolean |  | live-structure-snapshot |
| `core.fn_provision_app_user_from_request` | "p_request_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_record_activity_ping` | "p_session_id" "text", "p_organization_id" bigint, "p_application_id" bigint | "void" |  | live-structure-snapshot |
| `core.fn_record_login_event` | "p_session_id" "text", "p_organization_id" bigint, "p_application_id" bigint | "core"."user_login_session" |  | live-structure-snapshot |
| `core.fn_record_logout_event` | "p_session_id" "text" | "void" |  | live-structure-snapshot |
| `core.fn_reject_user_creation_request` | "p_request_id" bigint, "p_reason" "text" | "admin"."user_creation_request" |  | live-structure-snapshot |
| `core.fn_remove_access` | "p_user_id" bigint, "p_organization_id" bigint, "p_role_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_retire_app_user` | "p_user_id" bigint | "jsonb" | DELETE | live-structure-snapshot |
| `core.fn_role_assignable_in` | "p_role_id" bigint, "p_organization_id" bigint | boolean |  | live-structure-snapshot |
| `core.fn_role_grants_scope_ok` | "p_role_id" bigint | boolean | UPDATE | live-structure-snapshot |
| `core.fn_save_organization_application` | "p_organization_application_id" "uuid", "p_organization_id" bigint, "p_application_id" bigint, "p_status" boolean, "p_is_default" boolean, " | SETOF "core"."organization_application" |  | live-structure-snapshot |
| `core.fn_save_role_grants` | "p_role_id" bigint, "p_insert" "jsonb", "p_delete_ids" bigint[] | "jsonb" | UPDATE | live-structure-snapshot |
| `core.fn_stamp_org_theme_settings_audit` |  | "trigger" |  | live-structure-snapshot |
| `core.fn_stamp_theme_audit` |  | "trigger" |  | live-structure-snapshot |
| `core.fn_start_impersonation_session` | "p_target_user_id" bigint, "p_organization_id" bigint, "p_reason" "text" | "uuid" |  | live-structure-snapshot |
| `core.fn_submit_user_creation_request` | "p_requested_organization_id" bigint, "p_requested_application_id" bigint, "p_requested_role_id" bigint, "p_first_name" "text", "p_last_name | "admin"."user_creation_request" | CREATE | live-structure-snapshot |
| `core.fn_switch_application` | "p_application_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_switch_organization` | "p_organization_id" bigint | "jsonb" |  | live-structure-snapshot |
| `core.fn_sync_role_holders` | "p_role_id" bigint | "jsonb" | UPDATE | live-structure-snapshot |
| `core.fn_update_own_profile` | "p_first_name" "text", "p_last_name" "text", "p_display_name" "text", "p_profile_image_path" "text", "p_profile_image_updated_at" timestamp  | "void" |  | live-structure-snapshot |
| `core.fn_user_creation_request_touch_updated_at` |  | "trigger" |  | live-structure-snapshot |
| `core.is_current_user_admin` |  | boolean |  | live-structure-snapshot |
