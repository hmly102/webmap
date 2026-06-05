# Photo Web Map

A small static web app for plotting local JPG photos on a web map from their EXIF GPS coordinates.

## Features

- Satellite, OSM, and custom tile basemaps
- Drag and zoom map controls
- Local folder picker for JPG photos
- Browser-side EXIF GPS parsing
- Photo markers with map popups
- Group filtering by folder name

## Usage

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then visit:

```text
http://127.0.0.1:8765/index.html
```

Click `选择照片文件夹` and choose a folder containing JPG photos with GPS metadata.

## Notes

- Basemap tiles require internet access.
- The page does not upload photos; files are read locally by the browser.
- Browsers do not allow a web page to scan a local folder from a typed path, so use the folder picker.
