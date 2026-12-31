# Attendance Tracker

A mobile-friendly web app that helps students track subject-wise and overall attendance.

**Live demo:** https://geethikasai234-droid.github.io/attendance-tracker/

## Features

- Upload a timetable photo, or type the subjects day by day
- Mark each day as Present, Absent or Holiday, or change individual classes
- Subject-wise and overall attendance percentage
- Classes you need to attend, or can miss, to stay at 75%
- Daily record that can be viewed and corrected
- Light and dark mode

## How attendance is calculated

`Attendance % = classes attended / classes held × 100`

Holidays and unmarked days are not counted.

## Built with

- HTML, CSS and JavaScript (single file, no build step)
- [Tesseract.js](https://github.com/naptha/tesseract.js) for reading timetable photos in the browser
- `localStorage` for saving records

## Run it

1. Download or clone this repository.
2. Open `index.html` in a browser.

An internet connection is needed to read timetable photos.

## How to use

1. In **Timetable**, upload a photo or type your subjects, check them and save.
2. In **Mark**, record your attendance each day.
3. In **Report**, check your percentages.

## Limitations

- On GitHub Pages or Vercel, records stay in one browser and do not sync across devices. Clearing browser data erases them.
- Photo reading can make mistakes. It works best with a clear image that has days as rows.

## Author

Geethika, Computer Science and Engineering,
Gayatri Vidya Parishad College of Engineering (Autonomous), Visakhapatnam
