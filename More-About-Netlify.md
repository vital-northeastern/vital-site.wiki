We set up your website on Netlify so you will not need to any site configurations unless you have a developer and need more functionality. You'll mostly be redeploying the site after making a change on Contentful and managing your domain (ie: auto-renewal, billing, etc.). But here's some more information about Netlify for the future:

- Netlify automatically redeploys after every change to the `main` branch on Github. This is useful if you need to make a minor change to the code itself

- At the moment, if you make a change to Contentful, you will need to manually redeploy the site using the directions outlined in [Publish Changes to the Website (Netlify Redeploy)](https://www.notion.so/Publish-Changes-to-the-Website-(Netlify-Redeploy)). There is a way to configure Netlify such that it automatically redeploys after every Contentful publish or unpublish. In order to do so, follow the directions [here](https://www.netlify.com/blog/2020/04/24/automate-contentful-deploys-with-netlify-webhooks/)

- Netlify stores keys known as environment variables. There are currently two environment variables for Contentful in order for the website to present the correct information and photos. To access these environment variables, go to the "Site Settings" button of your website

![https://i.imgur.com/lGJJra8.jpg](https://i.imgur.com/lGJJra8.jpg)

Then click the "Build & deploy" dropdown on the left and then the "Environment" section here. If a developer requires more environment variables, they can add them here to keep them secure

![https://i.imgur.com/X6qYs0Q.jpeg](https://i.imgur.com/X6qYs0Q.jpeg)