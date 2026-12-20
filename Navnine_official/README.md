# Navnine website

A responsive, single-page website for Navnine Tech Solutions, built with HTML, Tailwind CSS, and custom CSS and JavaScript.

## Files

- `nav9.html` — the website.
- `Navnine (official logo).png` — the logo used in the header, hero, footer, and favicon. Keep it alongside the HTML file.
- `navnine.html` — an earlier version of the page.

## Preview

Open `nav9.html` in a browser. For a local web server, run this from the project directory:

```powershell
python -m http.server 8000
```

Then visit <http://localhost:8000/nav9.html>.

The page loads Tailwind CSS and fonts from CDNs, so those styles and fonts require an internet connection.

## Quote requests

Submitting the quote form opens a prefilled email in the visitor's default mail app. It does not send or store requests automatically; that requires an email service or backend integration.
