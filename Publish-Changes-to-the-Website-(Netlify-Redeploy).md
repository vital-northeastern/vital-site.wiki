Assuming you've made changes to Contentful and **published your changes there** (like changing a team member's picture), you might be wondering why that information is not immediately displaying on the website. In order to have this change reflected, you need to re-deploy the site on Netlify. Here is how you can do that:

1. Make sure you're logged onto the [Netlify](https://www.netlify.com/). Go to your site under "my sites". You should now be a on a page similar to this

![https://i.imgur.com/lGJJra8.jpg](https://i.imgur.com/lGJJra8.jpg)

2. Click the "Deploy" tab on the top bar. You should now be on a page like this

![https://i.imgur.com/74dG2gB.jpg](https://i.imgur.com/74dG2gB.jpg)

3. Click the "Trigger Deploy" dropdown button on the right. Click the first option of "Deploy Site"

![https://i.imgur.com/Vx8uWzu.jpg](https://i.imgur.com/Vx8uWzu.jpg)

4. The site will now start rebuilding. This process should take about a minute. You will first see a screen like below with "Deploy in progress"

![https://i.imgur.com/ZoRmA90.jpg](https://i.imgur.com/ZoRmA90.jpg)

After about a minute, the process will finish and you'll know it is done when you see "Site is live ✨" in the log

![https://i.imgur.com/HMnNCdH.jpg](https://i.imgur.com/HMnNCdH.jpg)

- ** If for some reason the build was not successful and you receive error messages, it's likely you made a change that was not allowed (ie: removed something you weren't supposed to) in the CMS. The error message may says something like "cannot query field `____` of page `_______`". Use this to add back in that component. If you redeploy the site and still cannot fix the error, please contact us and we'll look over it.*

You can scroll up and click one of the preview links to see the updated site. You can also just go to your website domain and check it out there too

![https://i.imgur.com/E36MX1p.jpg](https://i.imgur.com/E36MX1p.jpg)