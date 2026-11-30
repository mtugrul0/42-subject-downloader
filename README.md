# 42-subject-downloader

Download 42 subject PDFs from the command line.

Subject PDFs on `cdn.intra.42.fr` require a logged-in intra session, so a plain
`curl` returns `403 Forbidden` (and saves the HTML error page as a `.pdf`).
`42subj` sends your intra session cookie with the request and checks that what
it downloaded is actually a PDF.

## Install

```bash
git clone https://github.com/mtugrul0/42-subject-downloader.git
mkdir -p ~/.local/bin && cp 42-subject-downloader/42subj ~/.local/bin/ && chmod +x ~/.local/bin/42subj
```

Make sure `~/.local/bin` is in your `PATH`.

## Set up your session cookie

1. Log in to intra and open any intra page (e.g. `https://projects.intra.42.fr`).
2. Open DevTools → **Application** → **Cookies** → the intra domain.
3. Copy the **Value** of `_intra_42_session_production`.
4. Save it (input is hidden and stays out of your shell history):

```bash
mkdir -p ~/.config/42 && read -rs c && printf '%s' "$c" > ~/.config/42/cookie && chmod 600 ~/.config/42/cookie
```

Repeat this when the session expires — `42subj` will tell you.

## Usage

```bash
42subj <pdf_url> [output_file]
```

```bash
42subj https://cdn.intra.42.fr/pdf/pdf/227443/en.subject.pdf            # -> subject_227443.pdf
42subj https://cdn.intra.42.fr/pdf/pdf/227443/en.subject.pdf libft.pdf  # custom name
```

To get the URL: right-click the subject link on the project page → *Copy link address*.

## Security

Your session cookie gives full access to your intra account.

- Never commit `~/.config/42/cookie` or paste its value anywhere.
- The script passes the cookie to `curl` via stdin, so it doesn't show up in `ps`.

## Requirements

`bash`, `curl`

## License

MIT
