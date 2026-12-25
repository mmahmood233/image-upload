# image-upload

A Go and SQLite web forum where posts can include images. It extends [forum](https://github.com/mmahmood233/forum), my earlier project.

![A post with an image](docs/screenshots/post.png)

## Features

- Attach JPG, PNG or GIF images up to 20 MB to a post
- Register and log in, with bcrypt password hashes and cookie sessions
- Posts with categories, comments, likes and dislikes

## Run it

You need Go and a C compiler (for the SQLite driver).

```bash
git clone https://github.com/mmahmood233/image-upload.git
cd image-upload
go run .
```

Open http://localhost:8800. The database is created on first start, and images are saved in `uploads/`.

With Docker:

```bash
docker build -f dockerfile -t image-upload .
docker run -p 8800:8800 image-upload
```

## How it is organised

- `main.go`: routes and startup
- `functions/`: handlers, sessions, uploads and database code, plus `schema.sql`
- `temp/`: HTML templates and CSS

## Credits

Built at Reboot01 with [aalsaati](https://github.com/aalsaati) and wamohamed.
