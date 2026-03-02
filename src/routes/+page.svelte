<!--
@component
This is your page!
-->
<script>
  // Import all the news furniture components
  import ArticleHeader from '$lib/components/ArticleHeader.svelte';
  import ArticleBody from '$lib/components/ArticleBody.svelte';
  import Image from '$lib/components/Image.svelte';
  import RelatedLinks from '$lib/components/RelatedLinks.svelte';
  import ReadMore from '$lib/components/ReadMore.svelte';

  // Article metadata
  let headline = 'Dog poop data reveals New York City\'s crappiest block';
  let byline = 'Liam Quigley, Gothamist Team';
  let pubDate = '2026-02-19';

  // Related stories
  const relatedStories = [
    { headline: 'How America\'s top news organizations escape rigid publishing systems to design beautiful data-driven stories on deadline.', href: 'https://palewi.re/docs/coding-the-news/' },
    { headline: 'How to install, configure and use Visual Studio Code, GitHub and Copilot', href: 'https://palewi.re/docs/coding-the-news/scripts/week-1/' },
    { headline: "How to publish a website with Node.JS and GitHub Actions", href:"https://palewi.re/docs/coding-the-news/scripts/week-2/"},
  ];
</script>

<!-- This sets the page title in the browser tab -->
<svelte:head>
  <title>{headline} | NYCity News Service</title>
  <meta name="description" content="At the Craig Newmark Graduate School of Journalism at the City University of New York, change is in our DNA. That comes of being born in 2006, as the digital revolution was transforming our profession in ways none of us could have imagined." />
</svelte:head>

<!-- Your page content goes here -->
<div class="container">
  
  <!-- Article Header: Headline, byline, and publication date -->
  <ArticleHeader
    {headline}
    {byline}
    {pubDate}
  />

  <!-- Lead Image: Animated gif of students at the journalism school -->
  <Image
    src="/example-photo.gif"
    alt="The Craig Newmark Graduate School of Journalism is at 219 West 40th Street in Midtown Manhattan."
    caption="The Craig Newmark Graduate School of Journalism is at 219 West 40th Street in Midtown Manhattan."
    credit="Craig Newmark Graduate School of Journalism"
  />

  <!-- Article Body: The main story text with proper typography -->
  <ArticleBody>
    <p>
    A revolting reality has emerged as the snow from January’s storm melts away: New York City's dog owners don’t scoop their pets' poop from the sidewalks.
    </p>
    <p>
Sidewalks throughout the five boroughs resemble a dog run that’s been neglected for weeks. For reasons known only to irresponsible dog owners, the below-freezing stretch of cold weather was accompanied by a total breakdown in canine cleanup.
    </p>
    <p>
A review of 311 data confirms the obvious: New Yorkers are fed up with the brown minefields.
    </p>
    <p>
New Yorkers lodged just under 1,000 complaints about dog waste on city streets and sidewalks this year, an 81% increase from the same period in 2025. On Feb. 11 alone, people filed 77 complaints about dog waste.
  </p>
<ReadMore title="About this data">
  <p>
    The data was found on NYC Open Data and analyzed by the Gothamist Team.
  </p>
</ReadMore>

    </ArticleBody>
  
  </div>

 


