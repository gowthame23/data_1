# Data Projects Portfolio — Ejjurothu Gowtham

A single static page (HTML, CSS and a small script) with no build step, showing data analysis projects.

## Links

- **Live site:** https://gowthame23.github.io/data_1/
- **Source:** https://github.com/gowthame23/data_1

## Projects on the site

| Project | Live | Source |
|---|---|---|
| Landslide Risk Analysis (real NASA data) | Website: https://landslide-analysis-gowtham.streamlit.app, dashboard: https://gowthame23.github.io/data_1/dashboards/landslide/ | https://github.com/gowthame23/landslide-analysis |
| Student Success Analytics (synthetic data) | https://gowthame23.github.io/data_1/dashboards/student-success/ | https://github.com/gowthame23/edu_axis |
| Campus Operations Analytics (synthetic data) | https://gowthame23.github.io/data_1/dashboards/campus-operations/ | https://github.com/gowthame23/campus_pulse |
| IED-GCN research | https://ied-gcn-gowtham.streamlit.app | https://github.com/gowthame23/IED-GCN |

The dashboards in `dashboards/` are copies of the ones in each project. Each is a self-contained HTML file whose charts load Plotly or Leaflet from a CDN.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8080
```

## Files

- `index.html`: the page (project text matches `final/resumes/resume_data_analyst.html`)
- `style.css`: dark and light theme, moving background glow, scroll and hover animations (all switched off when the visitor's device asks for reduced motion)
- `script.js`: theme switch, mobile menu, typed words in the header, scroll reveal, count-up numbers and mouse effects. The page still shows everything if this file fails to load
- `img/`: project pictures: the landslide website, the two dashboards and the IED-GCN risk map
- `dashboards/`: the three dashboards
- `photo.jpg`, `Ejjurothu_Gowtham_Resume.pdf`: profile photo and downloadable resume
