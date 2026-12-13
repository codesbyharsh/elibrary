# 📚 ELibrary — online digital library

A digital library where readers browse a catalogue and read or download books in the browser, and an admin uploads and removes titles. Books and thumbnails are stored on **AWS S3**, metadata in **MongoDB Atlas**, and sign-in runs on **Firebase Authentication**. Built May 2023 – Apr 2024.

This repository is the **frontend**. The API is in [API-Elibrary](https://github.com/codesbyharsh/API-Elibrary).

<p align="center">
  <a href="https://elibra.vercel.app/"><img src="https://img.shields.io/badge/Live%20demo-elibra.vercel.app-1F4E79?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo" /></a>
  <a href="https://github.com/codesbyharsh/API-Elibrary"><img src="https://img.shields.io/badge/API-API--Elibrary-181717?style=for-the-badge&logo=github&logoColor=white" alt="API repo" /></a>
</p>

![ELibrary home](docs/elibrary.jpg)

| Part | Where | Status |
| --- | --- | --- |
| Frontend (Vercel) | [elibra.vercel.app](https://elibra.vercel.app/) | Live |
| Admin pages | [elibra.vercel.app](https://elibra.vercel.app/), shown after signing in with the admin account | Live |
| Backend API (Render) | [api-elibrary.onrender.com](https://api-elibrary.onrender.com) · code in [API-Elibrary](https://github.com/codesbyharsh/API-Elibrary) | Offline: the hosting free tier ran out |
| S3 storage | AWS | Offline: the AWS free tier expired |

> Because the API and the bucket are offline, the live demo shows the interface but cannot load or upload books. Everything works when run locally with your own MongoDB and S3 credentials.

---

## Features

**Readers**
- Email/password sign-up and login, forgot password (Firebase Authentication)
- Browse the catalogue with instant search; light and dark themes
- Read a book in an in-browser PDF viewer, or download it

**Admin**
- Upload a PDF with its thumbnail and metadata (stored on S3, indexed in MongoDB)
- Delete books
- Admin pages are shown only to the admin account

## Tech

React, Vite, Redux Toolkit, Chakra UI, Framer Motion, Firebase Authentication, `@react-pdf-viewer` (pdf.js) · API: Node.js, Express, Mongoose, Multer + multer-s3, AWS S3

---

## Run locally

```bash
git clone https://github.com/codesbyharsh/elibrary.git
cd elibrary
npm install
```

1. Create a Firebase project with Email/Password authentication enabled and put its config in `src/pages/LoginPage/firebase/config.js`.
2. Create `.env`:

   ```bash
   VITE_ADMIN=            # email of the account that gets the upload and delete pages
   ```

3. Point the API calls at your running [API-Elibrary](https://github.com/codesbyharsh/API-Elibrary) instance, then:

   ```bash
   npm run dev            # http://localhost:5173
   ```

---

## Screenshots

### Reader

| Login and registration | Password recovery |
| --- | --- |
| ![Login](./src/public/login_registration.png) | ![Password recovery](./src/public/password_recovery.png) |

| Home, dark theme | Home, light theme |
| --- | --- |
| ![Home dark](./src/public/home_dark_theme.png) | ![Home light](./src/public/home_light_theme.png) |

![Read a book](./src/public/read_book.png)

### Admin

| Upload | Delete |
| --- | --- |
| ![Upload](./src/public/upload_book.png) | ![Delete](./src/public/elibra_admin_delete.png) |

### Behind the scenes

| S3 bucket | Folders | Book files | Thumbnails |
| --- | --- | --- | --- |
| ![Bucket](./src/public/S3_Storage_bucket.png) | ![Folders](./src/public/S3_bucket_folders.png) | ![Books](./src/public/Books_Files.png) | ![Thumbnails](./src/public/Thumbnail_files.png) |

| Firebase users | MongoDB book records |
| --- | --- |
| ![Firebase users](./src/public/firebase_authentic_users_list.png) | ![MongoDB](./src/public/mongoDB_books_info.png) |

### Diagrams

| Flow chart | Sequence diagram |
| --- | --- |
| ![Flow chart](./src/public/Flow_chart.png) | ![Sequence diagram](./src/public/sequence_diagram.png) |

---

**Harshal Jadhav** · [Portfolio](https://portfolio-harshal-jadhav.vercel.app) · [LinkedIn](https://linkedin.com/in/codesbyharsh) · jadhavh655@gmail.com
