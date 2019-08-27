
## TODO - many things are yet to do. This is our roadmap

### Access - Making it easier to use

 * add to README a list of everything you can configure - pages, strings, behavior
 * document all
 * logout kills session. We should check if we're auto-creating sessions or put on a setting

### Code Quality

 * examine all TODOs in code
 * Move the error page at bottom of identity to its own module
 * look at doc_server for undocumented publics and bad format
 * add logging of various events
 * add debug/3 calls
 * make sure you're compatible with https://support.1password.com/compatible-website-design/
 * Run page against [lighthouse tool](https://chrome.google.com/webstore/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk)

### Security and Reliability

 * Check out https://github.com/OWASP/CheatSheetSeries for instrusion safety
 * if you don't use some stuff in login_crypto for remember_me, remove it
 * IP throttle registration & login

### Testing

 * add real integration tests
 * Try overriding login, registration, and forbidden pages
 * test remember me against changing accounts
 * test mismatched passwords in registration
 * make rest endpoints work, or at least test that they do
 * make sure pengines work

###  Additional login options

 * [[QR based methods]]
 * Make a decision about [[Social Login]]  
 
 * Allow 'username is email' - 
   * there are no true usernames, the username is just the users email.
   * accept the username or the email
 * admin logs in as user mode - to let admins change to being a user to help 'debug' user issues.
 * passwordless - to log in you give email and get a one-time link.
 * The [auth0.com](https://auth0.com/docs/api/authentication#introduction) APIs are useful for ideas
 * See the [[2 Factor Authentication]] page for other login forms

### Additional items on login/registration pages

 * Registration and/or login time CAPTCHA
   * Google recaptcha3 based  [Google docs for recaptcha2 & 3](https://developers.google.com/recaptcha/intro)
   * Google recaptcha2 based  [Sample PHP code](https://codeforgeek.com/google-recaptcha-tutorial/) 
 * 'remember me' - persistent cookie
   * make it work
   * expire remember me if user logs out
   * test remember me against changing accounts
 * validate uname char set to avoid faking via homoglyphs
 * password strength meter
 * Naughty word filtering for usernames
 * 'late login' - [Welie Web UX Patterns](http://www.welie.com/patterns/showPattern.php?patternID=login) defines late login. We already do this, but don't provide a reason. Add an option in the handler that defines an explanatory message why the user needs to log in. 
 * compliance
   * COPPA compliance (13/18, not 'inviting falsification')   https://www.internetlegalattorney.com/coppa-compliance-laws/
   * EU GDPR
   * this site uses cookies
   * agree to TOS
   * adult content warning
 * 2 Factor Authentication
   * SMS based
   * App based (eg with Authy, 1password, etc.), aka TOTP (Time based One Time Password)
   * Phone QR code scanning (suggested by ttmrichter, says it's common in China. see section below)
   * [Fido U2F standard apps](https://help.github.com/en/articles/configuring-two-factor-authentication#configuring-two-factor-authentication-using-fido-u2f)


### Additional Other Functionality

 * refuse to register duplicate emails (on an option) and user names.
 * Gravatar display
   * 'real' Gravatars
   * provide SWISH style svg-atars for those with sessions, logged in or not.
 * option on uname display inclusion that colors non-lower-ascii as a different color to prevent homoglyph spoofing
 * make a directive & another expansion that lets app programmer set a prefix as
requiring a role
 * Add a meta-inclusion \role_a that adds unauthorized class to link if user not logged in, or would
not be authorized (eg they are not role(admin) and page is role(admin))
 * Add an ajax endpoint that says yes/no an endpoint is authorized (pengine? naw, ajax)
 * native app support
 * phone based password recovery

### Expert system

It would be useful to have an expert system or _wizard_ that both leads the user through setup and 
performs a security check.

The [[Expert System]] has a separate page.

# 2FA design note

question for ttmrichter about QR code.

You mentioned one night in ##prolog that @FA using QR codes is common in

China. 

I'm wondering if this is the same method I know of as TOTP, or 'app' based.


Eg, here's how I log into my work stuff:

1. I install 'authy' app on my phone
2. I go to the workstuff.com website and log in, and in profile choose 'set up 2FA'
3. workstuff.com shows me a QR code, which I scan with Authy app. I never have to do this again.
4. Later I want to log into workstuff.com.  I do my normal 1FA uname/pw and am taken to a second page that asks me to type in a number.
5. I pull up Authy on my phone and it shows a number and a countdown of seconds of validity remaining.
6. I type in the number and submit, and it takes me to home page.

Or do you mean:

1. I install some app on phone, call it QRAuth (this could just be a QR code reader)
2. I enable QR based 2FA on playstuff.com
3. playstuff.com shows me a QR code. I visit this from my phone's app and am handed a cookie, which is
my credentials.
3. I want to log in to playstuff.com  - I use usual uname/pw and they take me to a page with a QR code. 
4. I scan the QR code with my phone, and am now logged in.

I guess the UX is that the page showing the QR code keeps a websocket, or polls
to know when to change, or there's an 'ok, I did that' button to take you to home page.


# DONE

* allow changing password
 * clean up all the redundancy in `login_database`, use `user_property`
 * make real persist API
 * make default persist API
* Design how configuration works. Don't just let it happen.
      * global settings - use settings library
      * how initialization works  (lazy?, application programmer calls?) - choose ap programmer
      * strings - local//1 works
      * page layout - override handler
 * add email activation
 * add debug email - just prints debug message
 * add styling support
* Add  checks on uname/pw size
* password forgot is stubbed in, Add pw reset email
 * Add assistance to prevent CSRF - app programmer adds an inclusion in the form as a hidden field, and the matching id handler checks if it's a matching hash.   https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.md
Can this be enforced by static analysis?
 * move all strings in default pages to some strings override predicate
