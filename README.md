# Smart Notices (`local_smartnotices`)

Smart Notices is a local plugin to publish targeted modal announcements across key Moodle locations.

## Repository

- GitHub: https://github.com/antoniomexdf-boop/moodle-local_smartnotices
- Suggested repository short description:
  - `Modal announcements for Moodle with role/location/date targeting (Moodle 4.5+).`

## Author and Contact

- Author: Jesus Antonio Jimenez Aviña
- Email: antoniomexdf@gmail.com
- Email (secondary): antoniojamx@gmail.com

## Documentation

- Complete manual (EN): `docs/MANUAL_EN.md`
- Manual completo (ES): `docs/MANUAL_ES.md`

## Screenshots

![Main notices listing with actions and status badges](screenshots/smartnotices_01.png)
![Add global notice form with scope, locations and role target](screenshots/smartnotices_02.png)
![Course notices listing with Add notice and Go to course buttons](screenshots/smartnotices_03.png)
![Course notice form with target group selection](screenshots/smartnotices_04.png)
![Modal preview with title and content](screenshots/smartnotices_05.png)
![Modal with confirmation button enabled](screenshots/smartnotices_06.png)
![Interaction report table per notice](screenshots/smartnotices_07.png)
![CSV export action from report page](screenshots/smartnotices_08.png)
![Sorted listing example with table controls](screenshots/smartnotices_09.png)

Recommended additional screenshots for GitHub and Moodle plugins page:

1. Course add/edit form with `Target group` (`All groups` and specific group).
2. Course toolbar with `Add notice` + `Go to course`.
3. Notice report page (interaction table).
4. CSV export example opened in spreadsheet software.
5. Listing sorted ascending and descending.

Screenshot source integrated from:

- `screenshots_smartnotices` (workspace source)

## Features (Free MVP)

- CRUD for notices.
- Global notices managed by administrators.
- Course-specific notices managed by teachers (inside their own course only).
- Teacher course notices can target a specific course group (when groups exist).
- Display by location:
  - Login page
  - Front page
  - Área personal (`/my`)
  - My courses (`/my/courses.php`)
  - Course view (`/course/view.php`)
- Target audience by role:
  - All users
  - Student
  - Teacher
  - Manager
- Active/inactive status.
- Optional hidden modal title.
- Optional confirmation button per notice.
- When confirmation is enabled, confirmed notices stop showing for that user.
- Start/end visibility dates.
- Paginated notice listing.
- Built-in metrics per notice: impressions, closes, confirmations, and CTR.
- Per-notice interaction report with CSV export (Excel-compatible).
- Accessible modal rendering with Mustache + AMD.
- English and Spanish language packs.

## Requirements

- Moodle 4.5+
- PHP 8.1+

## Installation

1. Copy folder `smartnotices` to `local/smartnotices`.
2. Go to **Site administration > Notifications**.
3. Complete the upgrade.
4. Purge caches after upgrade.

## Usage

- Global notices (admin/manager):
  - **Site administration > Plugins > Local plugins > Manage Smart Notices**
- Course notices (teacher with capability):
  - Open a course, then **Course notices**.

## Capabilities

- `local/smartnotices:manageglobalnotices`
- `local/smartnotices:managecoursenotices`
- `local/smartnotices:viewnotices`

## Moodle Plugins Directory Notes

- License: GPL v3 or later.
- Component: `local_smartnotices`.
- Plugin type: `local`.
- Requires: Moodle 4.5+ and PHP 8.1+.
- Includes:
  - `version.php`
  - `settings.php`
  - `db/access.php`
  - `db/install.xml`
  - `db/upgrade.php`
  - `classes/`, `forms/`, `templates/`, `amd/`, `lang/`, `pix/`
  - `README.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore`

## License

GNU GPL v3 or later.
