![euro_Office](https://codeberg.org/euro_Office/artwork/raw/branch/main/assets/banner.png)

# EuroOffice OpenCloud

> **Disclaimer:** euro_Office is an independent open-source fork hosted on Codeberg and is not affiliated with, endorsed by, or controlled by any of the upstream projects or integration providers referenced in this repository (including ONLYOFFICE, Ascensio System SIA, and others). euro_Office is entirely separate from "Euro-Office" (a GitHub organization associated with Nextcloud and IONOS). euro_Office maintains its own development roadmap, release cycle, and support channels.
>
All meaningful pull requests from ONLYOFFICE and Euro-Office on GitHub have been reviewed and, where applicable, synced into this fork. An automated watch is in place that continuously monitors and integrates relevant upstream developments.

A cloud storage platform with integrated Euro-Office Document Server editing capabilities. This project provides a Nextcloud-like experience with seamless document editing through the Document Server integration.

## Overview

EuroOffice OpenCloud is a self-hosted cloud storage solution that integrates with the ONLYOFFICE/Euro-Office Document Server to provide:

- **Secure file storage** with user authentication
- **Real-time document editing** for Office formats (DOCX, XLSX, PPTX)
- **Collaborative editing** with multiple users
- **File versioning** and history tracking
- **JWT-secured** communication with Document Server

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   EuroOffice OpenCloud                   │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────────┐       │
│  │  Express │◄──►│ Routes   │◄──►│ Controllers  │       │
│  │   Server │    │          │    │              │       │
│  └────┬─────┘    └──────────┘    └──────────────┘       │
│       │                                                 │
│  ┌────┴─────┐    ┌──────────┐    ┌──────────────────┐   │
│  │   Views  │    │  Public  │    │    Uploads/      │   │
│  │  (EJS)   │    │  (Static)│    │   (File Storage) │   │
│  └──────────┘    └──────────┘    └──────────────────┘   │
└─────┬────────────────────────────────────────────────────┘
      │
      │ JWT Token
      ▼
┌─────────────────────────────────────────────────────────┐
│              Document Server (External)                  │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Document   │  │    Sheet     │  │ Presentation │  │
│  │    Editor    │  │    Editor    │  │    Editor    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## Project Structure

```
eurooffice-opencloud/
├── app.js                 # Main Express application
├── package.json           # Dependencies and scripts
├── README.md              # This file
├── controllers/           # Business logic
│   ├── auth.js           # Authentication logic
│   └── files.js          # File operations
├── routes/               # Route definitions
│   ├── auth.js           # Authentication routes
│   └── files.js          # File management routes
├── views/                # EJS templates
│   ├── layout.ejs        # Base layout
│   ├── index.ejs         # Home page
│   ├── error.ejs         # Error page
│   ├── auth/
│   │   └── login.ejs     # Login page
│   └── files/
│       ├── list.ejs      # File list
│       └── editor.ejs    # Document editor
├── public/               # Static assets
│   ├── css/
│   │   └── style.css     # Main styles
│   └── js/
│       └── main.js       # Client-side JavaScript
└── uploads/              # File storage directory
```

## Installation

### Prerequisites

- Node.js 18+ and npm
- Document Server instance (optional for basic functionality)

### Setup

1. **Clone the repository**
   ```bash
   cd eurooffice-opencloud
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables** (optional)
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env`:
   ```env
   PORT=3000
   DOCUMENT_SERVER_URL=http://localhost:3001
   JWT_SECRET=your-secret-key-change-in-production
   SESSION_SECRET=session-secret-change-in-production
   NODE_ENV=development
   ```

4. **Start the application**
   ```bash
   npm start
   ```

5. **Access the application**
   Open http://localhost:3000 in your browser

## Usage

### Basic File Management

1. **Login** - Use any username/password for demo mode
2. **Upload files** - Click "Upload File" and select documents
3. **View files** - Browse your uploaded files
4. **Download files** - Click "Download" on any file
5. **Delete files** - Click "Delete" to remove files

### Document Editing

1. **Upload a supported document** (DOCX, XLSX, PPTX)
2. **Click "Edit"** to open the document in the editor
3. **Edit collaboratively** if Document Server is running
4. **Save changes** automatically syncs to storage

### Supported File Formats

**Editable formats:**
- Documents: `.docx`, `.doc`, `.odt`, `.rtf`, `.txt`
- Spreadsheets: `.xlsx`, `.xls`, `.ods`, `.csv`
- Presentations: `.pptx`, `.ppt`, `.odp`

**View-only formats:**
- Any other file type (downloadable)

## Document Server Integration

### How It Works

1. **JWT Authentication**: Files are secured with JWT tokens
2. **Callback URLs**: Document Server notifies the app of changes
3. **File URLs**: Editor fetches and saves files via REST API
4. **Real-time Sync**: Multiple users can edit simultaneously

### Configuration

Set `DOCUMENT_SERVER_URL` to your Document Server instance:
```env
DOCUMENT_SERVER_URL=https://your-document-server.com
```

Without Document Server, the editor page will show a placeholder.

## Security Considerations

⚠️ **This is a demo implementation**. For production:

1. **Replace mock authentication** with real user database
2. **Use strong JWT secrets** (minimum 256 bits)
3. **Enable HTTPS** in production
4. **Implement proper file authorization** checks
5. **Add rate limiting** to prevent abuse
6. **Validate file types** more strictly
7. **Use secure session cookies** (`secure: true`)

## Development

### Scripts

```bash
npm start        # Start the server
npm test         # Run tests (not implemented yet)
```

### Adding New Features

1. **New routes**: Add to `routes/` and register in `app.js`
2. **New controllers**: Add business logic to `controllers/`
3. **New views**: Create EJS templates in `views/`
4. **Static assets**: Place in `public/css/` or `public/js/`

## Troubleshooting

### Server won't start
- Check if port 3000 is already in use
- Verify Node.js version (18+)
- Run `npm install` to ensure dependencies are installed

### Files won't upload
- Check `uploads/` directory permissions
- Verify file size doesn't exceed 50MB limit

### Editor doesn't load
- Ensure Document Server is running at configured URL
- Check browser console for iframe errors
- Verify JWT token generation

## Contributing

This is part of the Euro-Office project. See the main repository for contribution guidelines.

## License

AGPL-3.0 - See LICENSE file for details

## Acknowledgments

- Based on ONLYOFFICE Document Server integration patterns
- Inspired by cloud storage platforms like Nextcloud
- Part of the Euro-Office project ecosystem
