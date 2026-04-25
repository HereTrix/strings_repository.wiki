# Roles and Permissions

StringsRepository uses project-scoped roles to control what each team member can do. Every user has one role per project; a user can have different roles in different projects.

## Role Hierarchy

**Owner** > **Admin** > **Editor** > **Translator**

## Permission Matrix

| Action | Translator | Editor | Admin | Owner |
|--------|:----------:|:------:|:-----:|:-----:|
| View translations | ✓ | ✓ | ✓ | ✓ |
| Edit translations | ✓ | ✓ | ✓ | ✓ |
| Set translation status to `in_review` | ✓ | ✓ | ✓ | ✓ |
| Set translation status to `approved` / `deprecated` | | ✓ | ✓ | ✓ |
| Create localization keys | | ✓ | ✓ | ✓ |
| Delete localization keys | | ✓ | ✓ | ✓ |
| Import translation files | | ✓ | ✓ | ✓ |
| Export translations | ✓ | ✓ | ✓ | ✓ |
| Add / remove languages | | | ✓ | ✓ |
| Create / manage bundles | | | ✓ | ✓ |
| Configure webhooks | | | ✓ | ✓ |
| Configure machine translation | | | ✓ | ✓ |
| Manage scopes | | | ✓ | ✓ |
| Create access tokens | | | ✓ | ✓ |
| View history | ✓ | ✓ | ✓ | ✓ |
| Invite team members | | | ✓ | ✓ |
| Change member roles | | | ✓ | ✓ |
| Remove members | | | ✓ | ✓ |
| Delete project | | | | ✓ |

## Role Descriptions

**Translator** — Focused on translation work only. Can edit translation values and move them to `in_review`. Cannot create or delete keys, manage languages, or change project settings.

**Editor** — Can do everything a Translator can, plus create and delete keys, import files, and approve/deprecate translations. Suitable for developers and localization managers.

**Admin** — Full project management access except participant management. Can configure all integrations, webhooks, languages, and bundles. Suitable for team leads.

**Owner** — Full control. Can invite, remove, and reassign members. There is always exactly one owner per project; ownership can be transferred by assigning the Owner role to another member.

## Changing a Member's Role

See [User invitation](User-invitation) for inviting new members, and see the **Participants** section of the project Info tab to change an existing member's role.

---

**See also:**
- [User invitation](User-invitation) — generating and activating invitation codes
- [Access tokens](Access-tokens) — separate read/write permissions for CLI and integrations
