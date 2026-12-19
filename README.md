![spookylogo2](https://user-images.githubusercontent.com/72758221/236322035-d9defb3f-5ac9-44e2-bb29-720a07f2fcbc.JPG)


# About

`A full stack app to upload audio pertaining to Horror Movie Sound Design using Cloudinary, MongoDB, express`

# Install

`npm install`

---

# Things to add

- Create a `.env` file in config folder and add the following as `key = value`
  - PORT = 2121 (can be any port example: 3000)
  - DB_STRING = `your database URI`
  - CLOUD_NAME = `your cloudinary cloud name`
  - API_KEY = `your cloudinary api key`
  - API_SECRET = `your cloudinary api secret`

  - GOOGLE_CLIENT_ID = `your google client id`
  - GOOGLE_CLIENT_SECRET = `your google client secret`
  

---

# Run

`npm start`
...Or to run in Development mode: `npm run dev`

--Production: `node server.js`


# NPM UPDATES!!!
-- There are still many npm pkgs that have newer versions. Check docs and see what ones need immediate attention.

# TODO's

> [!NOTE]
> On Brave browsers vfx-js has whole screen shaking instead of the vfx rendering only on #main-img at the landing page. UPDATE: This appears to be fixed setting overlow: hidden. Test everywhere to make sure!

`UPDATE OUTDATED NPM PACKAGES. do one at a time to check for issues.`

`Create a forgot password, reset password feature`

`User Profile Picture`

`Clean up CSS. Organize and maybe setup color variables.`

`Create a way for user to delete their profile`

`In Post page change Add a comment to stand out more from the background`

`Audio plays for 30 seconds regarless if the audio file stops before that`

`Get more info into about page and style it cleaner. Seriously, it's an ugly mess!`

`Clean up gradient toggle. Dropdown menu can get in the way, and choosing from dropdown menu doesn't make gradient change only the button does.`

# Google OAuth fixes
-- Try this in passport.js 
``` userName: profile.displayName || `user_${profile.id}`, ```
-- fix 'E11000 duplicate key error collection: horrorSoundDesign.users index: userName_1 dup key: { userName: null }' error. Maybe remove need to display name from google account and show email or have the google user choose an account name.


# Mobile 
`Maybe change the go to current sfxs button placement and design`
`Audio posts on feed page can get stacked weird looking on mobile devices.`

# For Future Cory - in case a new Node version breaks connect-flash
--What the failure would look like: after a Node upgrade, the app crashes the first time req.flash() runs with something like TypeError: util.isArray is not a function, pointing at node_modules/connect-flash/lib/flash.js.

--The fix when it happens: replace connect-flash with the small middleware ```javascriptmodule.exports = function flash() {
  return (req, res, next) => {
    if (req.flash) return next();

    req.flash = function (type, msg) {
      if (!req.session) throw new Error('req.flash() requires sessions');
      const store = (req.session.flash = req.session.flash || {});

      if (type && msg) {
        const list = (store[type] = store[type] || []);
        if (Array.isArray(msg)) list.push(...msg);
        else list.push(msg);
        return list.length;
      }
      if (type) {
        const msgs = store[type] || [];
        delete store[type];
        return msgs;
      }
      req.session.flash = {};
      return store;
    };

    next();
  };
};
```
, and your req.flash() calls keep working, then npm uninstall connect-flash.
and put this in server.js 
```javascript
const flash = require('./flash')
app.use(flash())
```

--One precaution worth adding to the note: this is most likely to bite when you bump your Node version, not when you update packages, so check the flash messages (a failed login, for example) any time you upgrade Node. Because the failure only appears when req.flash() actually runs, it could slip past a quick "does the app start" check.

--Check the Node release notes for when util.isArray is removed

