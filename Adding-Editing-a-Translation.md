We use [ react-i18next](https://react.i18next.com/) as internalization(i18n) library.

In `/src/i18n/locales` there is folders for each language. You need to create a folder with language you will add or you can click to a folder you want to edit.
<br>
![Folder structure](https://i.imgur.com/AnMVhGH.png)

In our structure there is translation file which is `translations.json` for each language. You need to create a new `translations.json` file under the folder you created or you can open a `translations.json` file you want to edit.
<br>
![Translation files](https://i.imgur.com/e0DOX3E.png)

After you finished your translation or edit you need to add your translation to `/src/i18n/index.js` like you can see from line 29, 32, 35
<br>
![Internalization index file](https://i.imgur.com/WnW8OPQ.png)

Finally you need to add your language to your language to `src/components/StartingPage/index.js` like this:
<br>
![Language options](https://i.imgur.com/Hm2BYkx.png)