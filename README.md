I build web maps that help utility teams check for fiber lines near planned excavations.

[Portfolio](https://mikehuang.dev/) · [Résumé](https://mikehuang.dev/resume/)

## Gradvane

Pick a major and a location in [Gradvane](https://gradvane.mikehuang.dev/). The map shows which nearby colleges offer it and lets you compare graduates’ median earnings.

Try [accounting near Madison](https://gradvane.mikehuang.dev/#major=accounting&from=Madison%2C+WI&at=43.088%2C-89.43&area=31540&miles=75). Marquette University is 76 miles from the search center. Move the slider from 75 to 100 miles and it appears in the list.

I used Python and DuckDB to split the College Scorecard data into one file per major. That way, changing the distance just filters the schools already in your browser.

[Source code](https://github.com/the-snowmen/Gradvane) · [How I built it](https://mikehuang.dev/projects/gradvane/)
