
 This is <a href="https://www.rocket.chat">Rocket.Chat</a>'s PWA GSoC branch based on ****************Angular 4****************. This whole branch is a part of ****************GSoC'2017****************. This branch was started from scratch and all the code was written during GSoC.
---

# All about Hack: 
## Before I Got Selected: 
  * ([#12](https://github.com/RocketChat/Rocket.Chat.PWA/pull/12)) - **Closed**   
_**About**_ : In this, i updated readme (docs) for getting started, added the procedure to test and also deployed a demo on firebase.   
_**Reason**_ : Previously, App was built on the top of Polymer but we were about to drop polymer and adapt Angular for GSoC Project,   
  * ([#13](https://github.com/RocketChat/Rocket.Chat.PWA/pull/13)) - **Closed**   
_**About**_ : In this, i upgraded codebase to Polymer 2.0 from Polymer 1.0.   
_**Reason**_ : Same as reason as of #12   

## Project Proposal - ([https://goo.gl/HpCa1M](https://goo.gl/HpCa1M))
## After I Got Selected: 
  * ([#16](https://github.com/RocketChat/Rocket.Chat.PWA/pull/16)) - **Closed**   
_**About**_ : In this, i initialised the project using **angular-cli** and added basic components.   
_**Reason**_ : The tree structure of containing folder wasn't right, so this PR was closed and another patched PR was made ([#17](https://github.com/RocketChat/Rocket.Chat.PWA/pull/17))   
  * ([#17](https://github.com/RocketChat/Rocket.Chat.PWA/pull/16)) - **Merged**   
_**About**_ : This PR, was a patched version of ([#16](https://github.com/RocketChat/Rocket.Chat.PWA/pull/16))   
* ([#19](https://github.com/RocketChat/Rocket.Chat.PWA/pull/19)) - **Merged**   
_**About**_ : In this, i added more basic config files and components.   
* ([#21](https://github.com/RocketChat/Rocket.Chat.PWA/pull/21)) - **Closed**   
_**About**_ : This PR, holds almost all the work done.    
_**Reason**_ : The PR got messed up a lot because of a lot of commits. So, i added new clean PR([#29](https://github.com/RocketChat/Rocket.Chat.PWA/pull/21)) was made after this.   
* ([#29](https://github.com/RocketChat/Rocket.Chat.PWA/pull/29)) - **Merged**   
_**About**_ : This PR, was a cleaner version of PR- ([#21](https://github.com/RocketChat/Rocket.Chat.PWA/pull/21)) with 1-2 more commits. **This PR can be referenced to see the main codebase.**    

## Issues
  * ([#22](https://github.com/RocketChat/Rocket.Chat.PWA/issues/22 ))- To track the milestone in the intial stages only. 
     
     
# About PWA
_As mentioned at **Google Developers Site** ([here](https://developers.google.com/web/progressive-web-apps/)) PWA bears these following features:_

_**Progressive Web Apps**_ are user experiences that have the reach of the web, and are:

  * **Reliable** - Load instantly and never show the downasaur, even in uncertain network conditions.  
  * **Fast** - Respond quickly to user interactions with silky smooth animations and no janky scrolling.   
  * **Engaging** - Feel like a natural app on the device, with an immersive user experience.<br>

This new level of quality allows Progressive Web Apps to earn a place on the user's home screen.

---
# About this project

### Live Demo- ([Click Here](https://rcpwa-1e945.firebaseapp.com/))   
#### Technology/Framework/Library Used:   


  * ### Angular 4
<img src="https://angular.io/assets/images/logos/angular/angular.png" width="100px" height="100px" alt="Angular 4" />   

  * ### RxJs
<img src="https://axxes.com/wp-content/uploads/2016/02/tech-reactivex.png" height="200px" alt="RxJs" />   

  * ### sw-precache & sw-toolbox (sw = Service Worker)   

  * ### Other Basic APIs like Websocket etc.   

---   

# For Developers(Contribution Guide)   
### Steps for getting started:   

  1- Install/Update your **CLI**   

  * Install
` npm install -g @angular/cli `   

OR

  * Update (Read on ([StackOverflow](https://stackoverflow.com/questions/43931986/how-to-upgrade-angular-cli-to-the-latest-version)))   

```
npm uninstall -g angular-cli
npm cache clean
npm install -g @angular/cli@latest
```   

  2- Clone this Repo   

` https://github.com/RocketChat/Rocket.Chat.PWA.git `   

  3- Install Node Dependencies   

` npm install`   

  4- Run   

` ng serve`   

## Production Build   

```
ng build --prod -aot
npm run precache                                  // for generating sw.js file in dist folder
ng serve --prod

```   

## Note: You may see an error regarding service worker. This is because service worker works over HTTPS, so in order to make it work correctly. You need to deploy it on some cloud like **Firebase**.   

---

# Repo Maintainers:   

## Mentors:   

  ### 1- Karl Prieb - [Github](https://github.com/karlprieb)   
  ### 2- Guilherme Gazzo - [Github](https://github.com/ggazzo)   

## GSoC Student:   
  ### 3- Naman Gupta - [Github](https://github.com/InsaneNaman)   


