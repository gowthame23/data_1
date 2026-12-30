# Data Projects Portfolio — Ejjurothu Gowtham

A single static page (HTML, CSS and a small script) with no build step, showing data analysis projects.

## Links

- **Live site:** https://gowthame23.github.io/data_1/
- **Source:** https://github.com/gowthame23/data_1

## Projects on the site

| Project | Live dashboard | Source |
|---|---|---|
| Global Landslide Risk Analysis (real NASA data) | https://gowthame23.github.io/data_1/dashboards/landslide/ | https://github.com/gowthame23/landslide-analysis |
| Student Success Analytics (synthetic data) | https://gowthame23.github.io/data_1/dashboards/student-success/ | https://github.com/gowthame23/edu_axis |
| Campus Operations Analytics (synthetic data) | https://gowthame23.github.io/data_1/dashboards/campus-operations/ | https://github.com/gowthame23/campus_pulse |

The dashboards in `dashboards/` are copies of the ones in each project. Each is a self-contained HTML file whose charts load Plotly or Leaflet from a CDN.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8080
```
