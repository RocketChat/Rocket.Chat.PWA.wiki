
 This is <a href="https://www.rocket.chat">Rocket.Chat</a>'s PWA GSoC branch based on ****************Angular 4****************. This branch is a part of ****************GSoC'2017****************. All the work done under this branch is part of GSoC. This branch was started from scratch and all the code was written under during GSoC.
---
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


