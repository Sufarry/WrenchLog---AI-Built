# WrenchLog

A self-hosted garage, vehicle maintenance and service manual manager built for people who like to work on their own stuff.

WrenchLog started as a personal project to keep track of a growing collection of vehicles and equipment. The idea is simple: keep service records, maintenance schedules, fluid specifications and searchable repair manuals in one place instead of digging through notes, PDFs and bookmarks.

Everything runs locally in Docker. There are no subscriptions, required cloud accounts or paid APIs.

## Features

- **Garage management** — Add cars, trucks, motorcycles, boats, equipment and other vehicles. Store engine, transmission, VIN or serial number, mileage or hours, and notes.
- **Maintenance history** — Record repairs, service dates, mileage, engine hours, costs and notes.
- **Maintenance tracking** — Keep track of upcoming services by date, mileage or engine hours.
- **Quick specs** — Save fluid types, capacities, filter numbers, torque specs and other commonly referenced information.
- **Service manual library** — Upload PDF manuals and offline CHARM HTML ZIP archives to individual vehicles.
- **Indexed search** — Search manual text across your library, including OCR for scanned PDF pages. Jump directly to the relevant PDF page or CHARM section.
- **CHARM manual viewer** — Browse the table of contents, linked procedures, diagrams and tables without extracting the archive.
- **Spec extraction** — Find suggested fluid types and capacities in CHARM manuals, with source links and a review step before applying them.
- **Mobile access** — Open WrenchLog in your phone's browser and add it to your home screen.

## Installation

### Docker Compose

Requirements:

- Docker with Docker Compose
- A machine with persistent local storage
- Internet access for the initial image build

Download the source or release archive and extract it. From the directory containing `compose.yaml` and `Dockerfile`, run:

```bash
docker compose up -d --build
```

Open the application in your browser:

```text
http://YOUR-SERVER-IP:8787
```

For a local installation on your own computer, you can use `http://localhost:8787`.

The Compose stack builds the image locally; a prebuilt registry image is not currently required or included. To change the external port, edit the first number in the port mapping in `compose.yaml`.

### TrueNAS SCALE / Dockge

1. Extract the project into a folder named `wrenchlog` within your configured Dockge stacks directory.
2. Make sure `compose.yaml`, `Dockerfile`, the Python source files and the `static/` directory are directly inside that folder.
3. Scan or refresh the stacks list in Dockge.
4. Deploy the WrenchLog stack.
5. Open `http://YOUR-TRUENAS-IP:8787`.

## Getting started

1. Click **Add vehicle** and enter the details for your car, truck, boat or equipment.
2. Enter your current mileage or engine hours.
3. Add a service record and set a follow-up interval or date as needed.
4. Fill out the vehicle's **Quick specs** tab with your regularly used specifications.
5. Open **Manuals** to upload service documentation.

### Service manuals

WrenchLog supports two manual formats:

| Format | How to use it |
| --- | --- |
| PDF | Upload the original PDF. Enable OCR if it is scanned. |
| CHARM | Upload an offline ZIP containing the CHARM HTML manual and its images. Leave the ZIP compressed. |

Wait for the manual to finish indexing, then search for things like `oil capacity`, `P0441`, `timing belt` or `wheel bearing torque`.

For an indexed CHARM manual, use **Browse manual** to navigate its sections. To extract specifications, go to **Quick specs → Find specs in manuals** and review the suggested values. Optional automatic filling only targets eligible blank fields; existing specifications are not overwritten automatically.

The extraction is rules-based and may miss specifications or find values for a different vehicle configuration. Always verify the source and confirm it applies to the exact engine, transmission and equipment before using a specification. Automatic extraction is currently supported for CHARM HTML, not PDFs.

Manuals are not included with WrenchLog. Upload only documents you are authorized to use. Live CHARM website URLs are not indexed; the importer requires a downloaded offline archive.

## Configuration

For optional password protection and upload limits, copy `.env.example` to `.env` if you do not already have an environment file, then edit it before deploying.

| Variable | Default | Description |
| --- | --- | --- |
| `APP_USERNAME` | `garage` | Username for optional Basic Auth |
| `APP_PASSWORD` | empty | Set a strong password to enable login |
| `MAX_UPLOAD_MB` | `500` | Maximum manual upload size in MiB |
| `MAX_PDF_PAGES` | `10000` | Maximum PDF pages per manual |
| `MAX_ARCHIVE_FILES` | `100000` | Maximum ZIP entry count |
| `MAX_ARCHIVE_EXPANDED_MB` | `4096` | Maximum declared expanded ZIP size in MiB |

WrenchLog is a personal home-network application. By default, it has no login. Basic authentication does not encrypt traffic over HTTP. Do not expose the app directly to the internet; use a private VPN or a properly secured HTTPS reverse proxy for remote access.

## Data and backups

By default, Docker mounts the local `data/` directory at `/data` inside the container. This stores the SQLite database, its search indexes, and the original uploaded manuals. No external database is needed.

For a dedicated TrueNAS dataset, change the mount in `compose.yaml`, for example:

```yaml
volumes:
  - /mnt/tank/apps/wrenchlog:/data
```

Keep the database on local storage, not a network-mounted SMB or NFS share.

To make a consistent backup with the default mount, run these commands in the stack directory:

```bash
docker compose stop
cp -a data "../wrenchlog-backup-$(date +%Y%m%d-%H%M%S)"
docker compose up -d
```

If you use a separate dataset, back up that actual dataset instead. Before updating, stop the stack and verify your backup. Replace the application source, preserve your existing data, environment file and customized Compose configuration, then rebuild with `docker compose up -d --build`.

## Tech stack

- Python and FastAPI
- SQLite with FTS5 full-text search
- HTML, CSS and vanilla JavaScript
- pypdf, lxml, Poppler and Tesseract
- Docker Compose

## Project status and roadmap

WrenchLog is still an early-stage project (v0.2.0), originally built for my own garage with the help of ChatGPT. I'm sharing it in case other people find it useful.

Some ideas for future updates:

- Improved automatic quick-spec discovery
- Optional self-hosted AI and web search for specifications
- Maintenance notifications
- Better installable mobile web app support

These are planned ideas, not requirements for the current release.

## Feedback

If you try WrenchLog and have ideas, run into bugs or have suggestions, feel free to open an issue. Include your app version, deployment environment and steps to reproduce the problem. Please remove private vehicle details, passwords and manual content from any logs or screenshots you share.

