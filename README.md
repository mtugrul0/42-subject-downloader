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
4. Save it:

```bash
42subj --set-cookie
```

Paste the value **once** and press **Enter**.

> [!NOTE]
> Nothing appears on screen while you paste. That's on purpose: the cookie stays
> off your screen and out of your shell history. Don't paste it a second time.

`42subj --set-cookie` saves the cookie to `~/.config/42/cookie` (readable only by you),
prints how many characters it saved, and checks it against intra right away.
If you pasted twice by accident, it notices and keeps a single copy.

To test the saved cookie at any time:

```bash
42subj --check
```

```text
Testing cookie...
Cookie is valid, you can download PDFs.
```

Sessions expire. When a download fails, `42subj` tells you to run `--set-cookie` again.

## Usage

```bash
42subj <pdf_url> [output_file]
```

```bash
42subj https://cdn.intra.42.fr/pdf/pdf/227443/en.subject.pdf        # -> en.subject.pdf
42subj https://cdn.intra.42.fr/pdf/pdf/227443/en.subject.pdf Libft  # -> Libft.pdf
```

`.pdf` is added to the output name if you leave it out.

## Language

Messages are in English. They switch to Turkish when your locale is Turkish
(`LANG=tr_TR.UTF-8`, for example). To pick the language yourself, set `SUBJ_LANG`:

```bash
echo 'export SUBJ_LANG=tr' >> ~/.bashrc   # Turkish
echo 'export SUBJ_LANG=en' >> ~/.bashrc   # English
```

Mesajlar Türkçe olsun istiyorsan yukarıdaki `SUBJ_LANG=tr` satırını kullan.

To get the URL: right-click the subject link on the project page → *Copy link address*.

## Security

Your session cookie gives full access to your intra account.

- Never commit `~/.config/42/cookie` or paste its value anywhere.
- The script passes the cookie to `curl` via stdin, so it doesn't show up in `ps`.
- `--check` only sends the cookie to `projects.intra.42.fr`; downloads only send it to the URL you give.

## Requirements

`bash`, `curl`

## License

MIT
