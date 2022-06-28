Here are ideas for exercises you may work on after finishing the basic [Tour of Heroes tutorial](https://angular.io/tutorial).

## Hookup App to Real Data API 

The Tour of Heroes uses a [mock in-memory data store](https://angular.io/tutorial/toh-pt6#simulate-a-data-server). For something more exciting, let's use a real data API hosted in AWS. See documentation here: [[Hero Data API]]. We may work on this exercise as a group.

## Add Loading Spinner for Asynchronous Requests

Right now the HTTP calls may take a while to load or update data, and we can improve the user experience by adding a loading spinner. To exaggerate the issue, I suggest using either your browser's dev tools to throttle your network speed, or use the `/slow-api` backend from the [[Hero Data API]] to simulate slow speeds.

Download the [loading spinner](https://github.com/zach27/angular-bootcamp-2022/blob/main/loading-spinner.png) from this repo and save it to your projects `src/assets/` folder. Then in the dashboard component, show the loading spinner while waiting for the top heroes to load.

TIP: Use a CSS animation similar to the following to make the spinner icon rotate. This animation takes 0.8 seconds to rotate the icon one full turn by 12ths each time (since there are 12 knobs in the icon).

```css
@keyframes spinner {
    to {
        transform: rotate(1turn);
    }
}

.spinner {
    animation: spinner 0.8s steps(12) infinite;
    width: 8rem;
}
```

Ideally, put the loading spinner in its own component so you can easily reuse it in other places.

## Handle API Failures Gracefully

The Tour of Heroes tutorial does not build in much error handling if backend requests fail. The "messages" feature surfaces some errors, but it is a very primitive option, and user experience could be better.

Use the `/unreliable-api` backend from the [[Hero Data API]] and add better error handling on failure (e.g. show error message and option to retry from the UI, do not keep showing loading spinner, etc.). This may involve moving some of the error handling logic from the `HeroService` and into the component(s). This will clutter up the components somewhat, but there are solutions for keeping components simple (e.g. [NgRx state management](#add-ngrx-state-management)).

## Add NgRx State Management

NgRx presents a new way of thinking about your application's data than the basic Tour of Heroes. NgRx promotes a cleaner architecture by pushing more of the logic to parts of the NgRx framework instead of piling it all in the components. There may be more involved to this exercise than others, but try to iteratively migrate parts of your app (e.g. loading the hero list) to NgRx instead of everything at once.

Introductory tutorial: https://ngrx.io/guide/store

See installation steps here: https://ngrx.io/guide/store/install

## Deploy App to AWS 

So far we have been running our Angular application locally. Now, let's deploy it to the cloud so we can access it from anywhere in the world. There are plenty of articles on the web explaining how to deploy an Angular application to AWS or Azure. For example, here is one for deploying to AWS S3: https://techdirectarchive.com/2021/08/31/how-to-deploy-an-angular-app-to-aws-s3/. Follow one of these walk-throughs to deploy to your preferred cloud provider.

## Configure Angular Universal for Server-Side Rendering

Large single-page applications can be slow on the initial load while downloading all the JavaScript and supporting assets. Server-side rendering can improve responsiveness by delivering an initial form of the application sooner. See tutorial and details here: [Server-side rendering (SSR) with Angular Universal](https://angular.io/guide/universal)