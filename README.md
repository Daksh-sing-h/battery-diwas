# Anushka’s birthday website

This is a static site and can be deployed directly to Netlify.

## Deploy

1. Open [Netlify Drop](https://app.netlify.com/drop).
2. Drag this project folder into the drop area. The root `index.html` opens the pre-flight page; choosing **Yes** leads to `birthday.html`.

The project also includes `netlify.toml` for standard Netlify deployments. Set the publish directory to `.` and leave the build command empty.

## Birthday video

The WhatsApp birthday clip is included at `assets/birthday-video.mp4` and loads in the gallery. Keep that asset with the site when deploying.

The uploaded photos and reaction images are bundled in `assets/`, so they do not depend on the original canvas export or external image URLs.
