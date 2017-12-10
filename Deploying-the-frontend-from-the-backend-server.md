During development, we can use different ports for our client and backend applications, but when we run into production we'll need the both of apps running on the same server. So, every time you run:

`npm run-script build`

from Terminal (ofc you are placed in the frontend/ directory), the Angular application will be built and copied into the /dist folder. The backend app will then use the most recent version of the client side.

The client part is accessible via the root route: "/".

![Example](https://image.prntscr.com/image/EHzw8Ei0SFyQE3D9MtfQ_w.png)