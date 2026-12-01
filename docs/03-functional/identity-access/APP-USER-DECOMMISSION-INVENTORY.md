# admin.app_user dependency inventory

Generated 2026-10-06 by `supabase/audits/app_user_dependency_inventory.py` against the linked project. **Read-only.** `admin.app_user`: 17 rows, 0 without `auth_user_id`.

| Surface | Count |
|---|---|
| Foreign keys onto `admin.app_user(user_id)` | 114 (10 identity-key, 104 actor/audit) |
| Functions whose SOURCE references app_user / legacy-id helpers | 106 (69 callable by `authenticated`, 4 using dynamic SQL) |
| RLS policies referencing them | 30 |
| Views / materialized views | 2 |
| Triggers (on app_user or calling a referencing function) | 44 |
| Numeric user/actor columns in admin, wfo, mfin, app_audit, public | 114 |
| Column defaults calling a legacy helper | 0 |
| Frontend source files (non-test) | 59 |
| Frontend test files | 69 |
| Edge Functions (non-test) | 8 |
| Edge Function tests | 5 |
| SQL test / rehearsal files | 38 |
| Historical migration files mentioning app_user (not rewritten) | 99 |

## Runtime blocker (login, session or active-account predicate) — functions (16)

- `admin.fn_auth_user_is_active(p_auth_user_id uuid)`
- `admin.fn_caller_user_id() [browser-callable]`
- `admin.fn_has_any_interface_privilege(p_interface_codes text[], p_privilege_code text) [browser-callable]`
- `admin.fn_is_active_app_user() [browser-callable]`
- `admin.fn_is_valid_user_organization(p_user_id bigint, p_organization_id bigint) [browser-callable]`
- `admin.fn_is_valid_user_role_assignment(p_user_id bigint, p_role_id bigint, p_organization_id bigint, p_application_id bigint, p_module_id bigint, p_interface_id bigint) [browser-callable]`
- `admin.fn_legacy_user_id_for(p_auth_user_id uuid)`
- `admin.fn_record_activity_ping(p_session_id text, p_organization_id bigint, p_application_id bigint) [browser-callable]`
- `admin.fn_record_login_event(p_session_id text, p_organization_id bigint, p_application_id bigint) [browser-callable]`
- `admin.fn_record_logout_event(p_session_id text) [browser-callable]`
- `admin.fn_switch_application(p_application_id bigint) [browser-callable]`
- `admin.fn_switch_organization(p_organization_id bigint) [browser-callable]`
- `admin.fn_update_own_profile(p_first_name text, p_last_name text, p_display_name text, p_profile_image_path text, p_profile_image_updated_at timestamp with time zone) [browser-callable]`
- `admin.fn_user_holds_admin_role(p_user_id bigint)`
- `mfin.fn_mfin_is_active_app_user() [browser-callable]`
- `mfin.fn_mfin_privileged_orgs(p_interface_codes text[], p_privilege_code text) [browser-callable]`

## Authorization dependency — functions (62)

- `admin.fn_administration_employee_directory() [browser-callable]`
- `admin.fn_assign_access(p_user_ids bigint[], p_organization_ids bigint[], p_role_id bigint) [browser-callable]`
- `admin.fn_can_manage_user_organization(p_organization_id bigint, p_privilege_code text) [browser-callable]`
- `admin.fn_can_reset_user_credentials(p_target_user_id bigint) [browser-callable]`
- `admin.fn_complete_organization_setup(p_payload jsonb) [browser-callable]`
- `admin.fn_create_descendant_organization(p_parent_organization_id bigint, p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_time_zone text, p_currency_code text, p_currency_symbol text) [dynamic SQL] [browser-callable]`
- `admin.fn_create_role_and_assign(p_organization_id bigint, p_application_id bigint, p_role_code text, p_role_name text, p_role_description text, p_grants jsonb, p_user_ids bigint[]) [browser-callable]`
- `admin.fn_delete_organization_cascade(p_organization_id bigint, p_confirmation text, p_reason text) [dynamic SQL] [browser-callable]`
- `admin.fn_disable_role_for_organization(p_organization_id bigint, p_role_id bigint) [browser-callable]`
- `admin.fn_effective_interface_privileges(p_user_id bigint, p_organization_id bigint)`
- `admin.fn_enable_role_for_organization(p_organization_id bigint, p_role_id bigint) [browser-callable]`
- `admin.fn_end_impersonation_session(p_session_id uuid, p_outcome text) [browser-callable]`
- `admin.fn_grant_application_admin_access_core(p_organization_id bigint, p_application_id bigint)`
- `admin.fn_hard_delete_role(p_role_id bigint, p_confirmation text) [browser-callable]`
- `admin.fn_onboard_organization(p_parent_organization_id bigint, p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_time_zone text, p_currency_code text, p_currency_symbol text, p_application_ids bigint[], p_admin_auth_user_id uuid, p_admin_email text, p_admin_display_name text, p_admin_first_name text, p_admin_last_name text, p_admin_phone text) [browser-callable]`
- `admin.fn_organization_deletion_impact(p_organization_id bigint) [browser-callable]`
- `admin.fn_organization_status_impact(p_organization_id bigint) [browser-callable]`
- `admin.fn_preview_organization_deletion(p_organization_id bigint) [browser-callable]`
- `admin.fn_protect_organization_hierarchy()`
- `admin.fn_protect_role_scope()`
- `admin.fn_provider_create_organization(p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_time_zone text, p_currency_code text, p_currency_symbol text) [dynamic SQL] [browser-callable]`
- `admin.fn_provisioning_diagnostics(p_app_user_id bigint) [browser-callable]`
- `admin.fn_remove_access(p_user_id bigint, p_organization_id bigint, p_role_id bigint) [browser-callable]`
- `admin.fn_retire_role(p_role_id bigint, p_confirmation text) [browser-callable]`
- `admin.fn_root_organization_owner_contacts() [browser-callable]`
- `admin.fn_save_role_grants(p_role_id bigint, p_insert jsonb, p_delete_ids bigint[]) [browser-callable]`
- `admin.fn_set_organization_owner_designation(p_organization_id bigint, p_user_id bigint, p_status boolean) [browser-callable]`
- `admin.fn_set_organization_status(p_organization_id bigint, p_status boolean, p_reason text) [browser-callable]`
- `admin.fn_set_user_organization_membership_status(p_user_id bigint, p_organization_id bigint, p_status boolean) [browser-callable]`
- `admin.fn_stamp_org_theme_settings_audit()`
- `admin.fn_stamp_theme_audit()`
- `admin.fn_start_impersonation_session(p_target_user_id bigint, p_organization_id bigint, p_reason text) [browser-callable]`
- `admin.fn_sync_employee_auth_user_id()`
- `admin.fn_sync_role_holders(p_role_id bigint) [browser-callable]`
- `admin.fn_validate_primary_organization_consistency()`
- `mfin.fn_mfin_allocate_payment(p_payload jsonb) [browser-callable]`
- `mfin.fn_mfin_allocate_receipt(p_payload jsonb) [browser-callable]`
- `mfin.fn_mfin_create_ap_invoice_core(p_header jsonb, p_lines jsonb)`
- `mfin.fn_mfin_create_ar_invoice_core(p_header jsonb, p_lines jsonb)`
- `mfin.fn_mfin_create_payment_core(p_payload jsonb)`
- `mfin.fn_mfin_create_receipt_core(p_payload jsonb)`
- `mfin.fn_mfin_has_privilege(p_organization_id bigint, p_interface_codes text[], p_privilege_code text) [browser-callable]`
- `mfin.fn_mfin_post_pending_documents() [browser-callable]`
- `mfin.fn_mfin_posting_batch_json(p_id uuid)`
- `mfin.fn_mfin_read_org(p_interface text)`
- `mfin.fn_mfin_setup_organization() [browser-callable]`
- `mfin.fn_mfin_setup_status() [browser-callable]`
- `mfin.fn_mfin_system_actor(p_organization_id bigint)`
- `mfin.fn_mfin_write_org(p_interface text, p_privilege text)`
- `wfo.fn_backfill_organization_administrators(p_dry_run boolean)`
- `wfo.fn_complete_lifecycle_task(p_lifecycle_task_id uuid, p_urgent_override_reason text) [browser-callable]`
- `wfo.fn_create_employee_record(p_organization_id bigint, p_auth_user_id uuid, p_app_user_id bigint, p_employee jsonb)`
- `wfo.fn_eligible_logins_for_employee(p_search text) [browser-callable]`
- `wfo.fn_employee_access(p_employee_id uuid) [browser-callable]`
- `wfo.fn_grant_employee_role(p_employee_id uuid, p_application_id bigint, p_role_id bigint) [browser-callable]`
- `wfo.fn_materialize_employee_role(p_target_auth_user_id uuid, p_organization_id bigint, p_role_id bigint)`
- `wfo.fn_provision_employee(p_payload jsonb) [browser-callable]`
- `wfo.fn_publish_process_template(p_process_template_id uuid, p_action text, p_make_default boolean) [browser-callable]`
- `wfo.fn_request_employee_login(p_employee_id uuid, p_application_id bigint, p_role_id bigint) [browser-callable]`
- `wfo.fn_review_employee_document(p_employee_document_id uuid, p_decision text, p_reason text) [browser-callable]`
- `wfo.fn_revoke_employee_role(p_employee_id uuid, p_role_id bigint) [browser-callable]`
- `wfo.fn_update_my_profile_photo(p_path text, p_updated_at timestamp with time zone) [browser-callable]`

## Requires replacement (the app_user-shaped provisioning workflow) — functions (13)

- `admin.fn_approve_user_creation_request(p_request_id bigint) [browser-callable]`
- `admin.fn_complete_organization_onboarding(p_organization_code text, p_organization_name text, p_organization_type text, p_country_id bigint, p_state_id bigint, p_city_id bigint, p_time_zone text, p_currency_code text, p_currency_symbol text, p_application_ids bigint[]) [dynamic SQL] [browser-callable]`
- `admin.fn_create_app_user_profile(p_auth_user_id uuid, p_organization_id bigint, p_email text, p_display_name text, p_first_name text, p_last_name text, p_role_id bigint) [browser-callable]`
- `admin.fn_create_login_profile(p_auth_user_id uuid, p_organization_id bigint, p_login_email text, p_invitation_email text, p_work_email text, p_display_name text, p_first_name text, p_last_name text, p_phone text, p_account_state text)`
- `admin.fn_provision_app_user_from_request(p_request_id bigint, p_auth_user_id uuid) [browser-callable]`
- `admin.fn_reject_user_creation_request(p_request_id bigint, p_reason text) [browser-callable]`
- `admin.fn_signup_register_user(p_auth_user_id uuid, p_email text, p_first_name text, p_last_name text)`
- `admin.fn_submit_user_creation_request(p_requested_organization_id bigint, p_requested_application_id bigint, p_requested_role_id bigint, p_first_name text, p_last_name text, p_display_name text, p_personal_email text, p_work_email text, p_phone text, p_address text, p_manager_user_id bigint, p_requested_start_date date, p_requesting_employee_id uuid) [browser-callable]`
- `admin.fn_submit_user_creation_request_with_assignments(p_first_name text, p_last_name text, p_display_name text, p_personal_email text, p_work_email text, p_phone text, p_address text, p_manager_user_id bigint, p_requested_start_date date, p_assignments jsonb) [browser-callable]`
- `admin.fn_user_creation_request_record_status_history()`
- `wfo.fn_eligible_app_users_for_employee(p_search text) [browser-callable]`
- `wfo.fn_hire_employee(p_payload jsonb) [browser-callable]`
- `wfo.fn_link_employee_login(p_employee_id uuid, p_user_id bigint) [browser-callable]`

## Compatibility / audit-only (actor stamping) — functions (15)

- `admin.fn_assert_identity_pair()`
- `wfo.fn_wfo_department_stamp_audit()`
- `wfo.fn_wfo_employee_certification_stamp_audit() [browser-callable]`
- `wfo.fn_wfo_employee_document_guard() [browser-callable]`
- `wfo.fn_wfo_employee_document_stamp_audit() [browser-callable]`
- `wfo.fn_wfo_employee_job_history_guard()`
- `wfo.fn_wfo_employee_manager_history_guard()`
- `wfo.fn_wfo_employee_personal_stamp_audit()`
- `wfo.fn_wfo_employee_project_stamp_audit()`
- `wfo.fn_wfo_employee_stamp_audit()`
- `wfo.fn_wfo_job_stamp_audit()`
- `wfo.fn_wfo_operations_stamp_audit()`
- `wfo.fn_wfo_skill_stamp_audit()`
- `wfo.fn_wfo_timesheet_guard()`
- `wfo.fn_wfo_timesheet_record_history()`

## Runtime blocker — RLS policies (30)

- `admin.app_user` — app_user_select
- `admin.application` — application_select
- `admin.application_interface` — application_interface_select
- `admin.application_module` — application_module_select
- `admin.city` — city_select
- `admin.code_list` — mfin_code_list_select
- `admin.code_value` — mfin_code_value_select
- `admin.country` — country_select
- `admin.privilege` — privilege_select
- `admin.role_application` — role_application_select
- `admin.state` — state_select
- `admin.user_context` — user_context_select
- `admin.user_creation_request` — user_creation_request_select
- `admin.user_organization` — user_organization_select
- `admin.user_role` — user_role_select
- `app_audit.user_login_session` — user_login_session_select
- `mfin.currency` — mfin_currency_select
- `storage.objects` — employee manages own documents
- `storage.objects` — employee manages own profile photo
- `wfo.wfo_employee` — wfo_employee_profile_select
- `wfo.wfo_employee_address` — wfo_employee_address_self_select
- `wfo.wfo_employee_contact` — wfo_employee_contact_self_select
- `wfo.wfo_employee_document` — wfo_employee_document_evidence_scope
- `wfo.wfo_employee_document` — wfo_employee_document_evidence_self_select
- `wfo.wfo_employee_document` — wfo_employee_document_self_insert
- `wfo.wfo_employee_document` — wfo_employee_document_self_update
- `wfo.wfo_employee_document` — wfo_employee_document_task_insert
- `wfo.wfo_employee_skill` — wfo_employee_skill_self_insert
- `wfo.wfo_employee_skill` — wfo_employee_skill_self_select
- `wfo.wfo_employee_skill` — wfo_employee_skill_self_update

## Runtime blocker — views (2)

- `admin.v_organization_user_access`
- `admin.v_user_effective_access`

## Triggers (44)

- `admin.app_user` — trg_validate_app_user_primary_organization
- `admin.app_user` — trg_app_user_auth_user_id_sync
- `admin.organization` — trg_protect_organization_hierarchy
- `admin.organization_theme_settings` — trg_org_theme_settings_audit
- `admin.role` — trg_protect_role_scope
- `admin.themes` — trg_themes_stamp_audit
- `admin.user_context` — trg_assert_identity_pair
- `admin.user_creation_request` — trg_user_creation_request_record_status_history
- `admin.user_organization` — trg_assert_identity_pair
- `admin.user_organization` — trg_validate_user_organization_primary
- `admin.user_role` — trg_assert_identity_pair
- `wfo.wfo_department` — trg_wfo_department_stamp_audit
- `wfo.wfo_document_type` — trg_wfo_document_type_stamp_audit
- `wfo.wfo_employee` — trg_wfo_employee_stamp_audit
- `wfo.wfo_employee_address` — trg_wfo_employee_address_stamp_audit
- `wfo.wfo_employee_certification` — trg_wfo_employee_certification_stamp_audit
- `wfo.wfo_employee_compensation` — wfo_employee_compensation_stamp_audit
- `wfo.wfo_employee_contact` — trg_wfo_employee_contact_stamp_audit
- `wfo.wfo_employee_document` — trg_wfo_employee_document_stamp_audit
- `wfo.wfo_employee_document` — trg_wfo_employee_document_guard
- `wfo.wfo_employee_job_history` — trg_wfo_employee_job_history_guard
- `wfo.wfo_employee_manager_history` — trg_wfo_employee_manager_history_guard
- `wfo.wfo_employee_personal` — trg_wfo_employee_personal_stamp_audit
- `wfo.wfo_employee_process` — trg_wfo_employee_process_stamp_audit
- `wfo.wfo_employee_project` — trg_wfo_employee_project_stamp_audit
- `wfo.wfo_employee_skill` — trg_wfo_employee_skill_stamp_audit
- `wfo.wfo_job` — trg_wfo_job_stamp_audit
- `wfo.wfo_job_pay_band` — wfo_job_pay_band_stamp_audit
- `wfo.wfo_knowledge_article` — trg_wfo_knowledge_article_stamp_audit
- `wfo.wfo_leave_request` — trg_wfo_leave_request_stamp_audit
- `wfo.wfo_onboarding_item` — trg_wfo_onboarding_item_stamp_audit
- `wfo.wfo_process_template` — trg_wfo_process_template_stamp_audit
- `wfo.wfo_process_template_requirement` — trg_wfo_process_template_requirement_stamp_audit
- `wfo.wfo_process_template_requirement_type` — trg_wfo_process_template_requirement_type_stamp_audit
- `wfo.wfo_process_template_task` — trg_wfo_process_template_task_stamp_audit
- `wfo.wfo_process_template_task_dependency` — trg_wfo_process_template_task_dependency_stamp_audit
- `wfo.wfo_project` — trg_wfo_project_stamp_audit
- `wfo.wfo_requirement` — trg_wfo_requirement_stamp_audit
- `wfo.wfo_skill` — trg_wfo_skill_stamp_audit
- `wfo.wfo_task` — trg_wfo_task_stamp_audit
- `wfo.wfo_timesheet` — trg_wfo_timesheet_stamp_audit
- `wfo.wfo_timesheet` — trg_wfo_timesheet_guard
- `wfo.wfo_timesheet` — trg_wfo_timesheet_record_history
- `wfo.wfo_timesheet_entry` — trg_wfo_timesheet_entry_stamp_audit

## Foreign keys — identity keys (10) — must be replaced by auth_user_id before the table can go

- `admin.organization_owner_designation.user_id`
- `admin.user_activation_event.app_user_id`
- `admin.user_context.user_id`
- `admin.user_creation_request.created_app_user_id`
- `admin.user_invitation.app_user_id`
- `admin.user_organization.user_id`
- `admin.user_role.user_id`
- `admin.user_role.user_id`
- `app_audit.user_login_session.app_user_id`
- `wfo.wfo_employee.app_user_id`

## Foreign keys — actor / audit columns (104) — need UUID equivalents (Stage 1) before the numeric columns are dropped

- `admin.access_change_audit.actor_user_id` (ON DELETE SET NULL)
- `admin.access_change_audit.target_user_id` (ON DELETE SET NULL)
- `admin.app_user.created_by_user_id` (ON DELETE NO ACTION)
- `admin.app_user.requested_by_user_id` (ON DELETE NO ACTION)
- `admin.organization.created_by` (ON DELETE NO ACTION)
- `admin.organization.updated_by` (ON DELETE NO ACTION)
- `admin.organization_deletion_manifest.actor_user_id` (ON DELETE SET NULL)
- `admin.organization_owner_designation.designated_by_user_id` (ON DELETE RESTRICT)
- `admin.organization_owner_designation.removed_by_user_id` (ON DELETE RESTRICT)
- `admin.organization_status_audit.actor_user_id` (ON DELETE SET NULL)
- `admin.organization_theme_settings.updated_by` (ON DELETE NO ACTION)
- `admin.role.created_by` (ON DELETE NO ACTION)
- `admin.role.updated_by` (ON DELETE NO ACTION)
- `admin.role_interface_privilege.created_by` (ON DELETE NO ACTION)
- `admin.role_interface_privilege.updated_by` (ON DELETE NO ACTION)
- `admin.themes.created_by` (ON DELETE NO ACTION)
- `admin.user_creation_request.approved_by_user_id` (ON DELETE NO ACTION)
- `admin.user_creation_request.manager_user_id` (ON DELETE NO ACTION)
- `admin.user_creation_request.provisioned_by_user_id` (ON DELETE NO ACTION)
- `admin.user_creation_request.rejected_by_user_id` (ON DELETE NO ACTION)
- `admin.user_creation_request.requested_by_user_id` (ON DELETE NO ACTION)
- `admin.user_creation_request_status_history.changed_by_user_id` (ON DELETE RESTRICT)
- `admin.user_invitation.created_by_user_id` (ON DELETE RESTRICT)
- `admin.user_role.assigned_by` (ON DELETE NO ACTION)
- `app_audit.access_change_audit.actor_user_id` (ON DELETE NO ACTION)
- `app_audit.access_change_audit.target_user_id` (ON DELETE NO ACTION)
- `app_audit.event.actor_user_id` (ON DELETE NO ACTION)
- `app_audit.impersonation_audit.initiator_user_id` (ON DELETE NO ACTION)
- `app_audit.impersonation_audit.target_user_id` (ON DELETE NO ACTION)
- `app_audit.installation_state.completed_by_user_id` (ON DELETE NO ACTION)
- `app_audit.password_admin_audit.actor_user_id` (ON DELETE NO ACTION)
- `app_audit.password_admin_audit.target_user_id` (ON DELETE NO ACTION)
- `wfo.wfo_department.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_department.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_document_type.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_document_type.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_address.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_address.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_certification.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_certification.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_certification.verified_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_compensation.created_by` (ON DELETE NO ACTION)
- `wfo.wfo_employee_compensation.updated_by` (ON DELETE NO ACTION)
- `wfo.wfo_employee_contact.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_contact.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_document.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_document.reviewed_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_document.submitted_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_document.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_job_history.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_job_history.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_manager_history.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_manager_history.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_personal.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_personal.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_process.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_process.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_project.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_project.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_skill.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_skill.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_employee_skill.verified_by` (ON DELETE RESTRICT)
- `wfo.wfo_job.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_job.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_job_pay_band.created_by` (ON DELETE NO ACTION)
- `wfo.wfo_job_pay_band.updated_by` (ON DELETE NO ACTION)
- `wfo.wfo_knowledge_article.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_knowledge_article.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_leave_request.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_leave_request.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_lifecycle_requirement.exception_approved_by` (ON DELETE RESTRICT)
- `wfo.wfo_lifecycle_task_approval.decided_by` (ON DELETE RESTRICT)
- `wfo.wfo_lifecycle_task_evidence.linked_by` (ON DELETE RESTRICT)
- `wfo.wfo_onboarding_item.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_onboarding_item.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template.published_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_requirement.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_requirement.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_requirement_type.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_requirement_type.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_task.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_task.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_task_dependency.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_process_template_task_dependency.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_project.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_project.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_requirement.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_requirement.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_skill.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_skill.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_task.completed_by` (ON DELETE RESTRICT)
- `wfo.wfo_task.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_task.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet.decided_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet.submitted_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet_entry.created_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet_entry.updated_by` (ON DELETE RESTRICT)
- `wfo.wfo_timesheet_history.actor_user_id` (ON DELETE RESTRICT)

## Numeric user/actor columns WITHOUT a foreign key to app_user (3) — still legacy ids, still need UUID equivalents

- `admin.app_user.user_id`
- `admin.v_organization_user_access.user_id`
- `admin.v_user_effective_access.user_id`

## Frontend source files (59)

- src/App.tsx
- src/components/layout/UserMenu.tsx
- src/components/layout/context-switcher-lists.tsx
- src/features/access-control/components/AssignAccessTab.tsx
- src/features/access-control/components/DataAccessTab.tsx
- src/features/access-control/components/OperationReceipt.tsx
- src/features/access-control/components/PreviewAccessTab.tsx
- src/features/access-control/components/RemoveAccessTab.tsx
- src/features/access-control/components/UserAssignmentsTab.tsx
- src/features/app-users/components/AppUserForm.tsx
- src/features/app-users/components/ProvisioningDiagnosticsPanel.tsx
- src/features/app-users/pages/AppUserListPage.tsx
- src/features/app-users/pages/CreateAppUserPage.tsx
- src/features/app-users/pages/EditAppUserPage.tsx
- src/features/app-users/services/app-user.service.ts
- src/features/app-users/services/membership.service.ts
- src/features/app-users/types/app-user.types.ts
- src/features/app-users/types/organization-owner.types.ts
- src/features/app-users/validation/app-user.schema.ts
- src/features/applications/components/ApplicationForm.tsx
- src/features/auth/context/AuthContext.tsx
- src/features/auth/pages/BootstrapPage.tsx
- src/features/auth/pages/OrganizationSetupPage.tsx
- src/features/auth/pages/SignUpPage.tsx
- src/features/auth/services/access.service.ts
- src/features/auth/services/auth.service.ts
- src/features/auth/services/grants.service.ts
- src/features/auth/services/organization-context.service.ts
- src/features/auth/services/signup.service.ts
- src/features/auth/types/auth.types.ts
- src/features/impersonation/components/ImpersonationSearchModal.tsx
- src/features/impersonation/components/StartImpersonationDialog.tsx
- src/features/impersonation/context/ImpersonationContext.tsx
- src/features/impersonation/pages/ImpersonationPickerPage.tsx
- src/features/mfin/screens/PartyScreen.tsx
- src/features/mfin/services/mfin-master-data.gateway.ts
- src/features/mfin/services/mfin-organization.ts
- src/features/mfin/vendor/lib/auth-context.ts
- src/features/organization-applications/components/OrganizationApplicationForm.tsx
- src/features/organization-applications/services/organization-application.service.ts
- src/features/organization-theme/context/OrganizationThemeContext.tsx
- src/features/organizations/components/OrganizationCascadeDeleteDialog.tsx
- src/features/organizations/components/OrganizationForm.tsx
- src/features/organizations/services/organization.service.ts
- src/features/organizations/types/organization.types.ts
- src/features/parties/services/party.service.ts
- src/features/profile/pages/MyProfilePage.tsx
- src/features/profile/services/profile.service.ts
- src/features/role-interfaces/services/role-interface.service.ts
- src/features/user-creation-requests/components/UserCreationRequestForm.tsx
- src/features/user-creation-requests/pages/UserCreationRequestListPage.tsx
- src/features/user-creation-requests/services/user-creation-request.service.ts
- src/features/user-creation-requests/types/user-creation-request.types.ts
- src/features/user-roles/components/UserRoleForm.tsx
- src/features/user-roles/pages/UserRoleListPage.tsx
- src/features/user-roles/types/user-role.types.ts
- src/features/wfo/pages/EmployeeListPage.tsx
- src/features/wfo/services/wfo-employee.service.ts
- src/lib/db.ts

## Edge Functions (8)

- supabase/functions/bootstrap-administrator/index.ts
- supabase/functions/change-own-password/index.ts
- supabase/functions/create-app-user/index.ts
- supabase/functions/onboard-organization/index.ts
- supabase/functions/provision-app-user/index.ts
- supabase/functions/set-temporary-password/index.ts
- supabase/functions/set-user-password/index.ts
- supabase/functions/signup-user/index.ts

## Safe to remove / historical

- 99 historical migration files mention `app_user`; they are history and are not rewritten.
- 69 frontend tests, 5 Edge Function tests and 38 SQL test/rehearsal files will be rewritten together with the code they cover.
