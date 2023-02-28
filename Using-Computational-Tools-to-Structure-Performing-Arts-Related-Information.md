# What is the Most Important Event Information to Structure?

To improve the search and discovery of an event, the following common Schema.org elements should be included on your website event page as markup:

* Event name: The title of the event.
* Event type: The type of category of event, such as music, theater, conference, etc.
* Event description: A brief text-based overview of the event.
* Event date and time: The start and end date and time of the event.
* Event location: The address or venue where the event will be held.
* Ticket information: How to purchase tickets for the event, including ticket name, price, and purchase link.
* Organizer information: Information about the organization or individual hosting the event, such as name, website, and contact information.
* Additional information that can be structured include event images, performers, sponsors, and accessibility information.

Remember that this is markup that computers will be able to process, meaning it’s there in the background of your website, it doesn’t appear on the page for humans to see and read unless they want to look at your page source code.

Most performances have a show run or schedule. In this case, where there are several different performances across different days, each with individual tickets, you will need to generate a separate Event element for each performance. 

By structuring this information using schema.org markup, search engines and language models can more easily understand the context and relevance of the performing arts event, and display the information in search results and other applications in a more user-friendly way. This can lead to increased visibility, discoverability, and engagement with the event.

# Case studies

## Structuring a performing arts event with Schema.org using GPT-3 

Please see the archived listing for bluemouth inc.’s Cafe Sarajevo which is available to access on the Progress Festival website: 
Website URL: [Cafe Sarajevo - Progress Festival](progressfestival.org/programming/cafe-sarajevo)

Cafe Sarajevo is a good example of an archived show listing. All of the details, including the house program are available for researchers to access, even after the show has completed. If we look closer, no structuring of the content using schema.org currently exists on the page. 

To add structured information to the site, here’s how we could go about it:

### Step 1: Create an account on GPT-3 [https://chat.openai.com/chat](https://chat.openai.com/chat)

### Step 2: Fill out the following information in the provided template

Schema Properties | Replace with your event information:
-- | --
Event type | Theatre Event, Dance Event, Music Event
Event name | Cafe Sarajevo
Event description | An immersive theatrical experience exploring the borders that divide and unite us, within the framework of a live podcast. Café Sarajevo follows protagonist, Lucy Simic, as she travels to her father’s birthplace, Bosnia. Along the way, we explore divided cities and the notion of “human nature”, asking the question: what causes a nation to divide, and begin to hate the very people and culture that it used to see at its own? With story, dance, game, music, 360° video, and by casting the audience as characters in the story, internationally acclaimed performance makers bluemouth inc. create a fast-paced, intimate, and thoughtful exploration about nationalism, racial bias and war tourism. An excerpt of Café Sarajevo was shared with sold-out houses as part of the 2018 SummerWorks Lab, where it received honourable mention for the Buddies in Bad Times Vanguard Award for Risk and Innovation. SummerWorks is thrilled to now present the North American premiere of the fully realized work for Toronto audiences.
Event start date | Thursday Jan. 30, 2020 at 9:00PM
Event end date | Thursday Jan. 30, 2020 at 10:30PM
Event location | Franco Boni Theatre - The Theatre Centre, 1115 Queen St W Toronto, ON Canada
Ticket information | Ticket name: Single Ticket<br>Ticket price: $25.00 CAD<br>Link to purchase: https://tickets.theatrecentre.org/TheatreManager/1/tmEvent/tmEvent293.html
Image |  http://progressfestival.org/wp-content/uploads/2019/11/Sarajevo_1400x600-1024x439.jpg
Organizer Information | SummerWorks

### Step 3: Prompt GPT-3 with the following: 

Provide GPT-3 with the following prompt: 

“Please structure the following using schema.org, provide the code in JSON-LD, and wrap the code in the appropriate script tag <script type="application/ld+json">.”

[copy and insert the text from the template in Step 2]

### Step 4: Press enter. 

This prompt request will return a script similar to the following:

```
<script type="application/ld+json">
{
  "@context": "http://schema.org",
  "@type": "Event",
  "name": "Cafe Sarajevo",
  "description": "An immersive theatrical experience exploring the borders that divide and unite us, within the framework of a live podcast. Café Sarajevo follows protagonist, Lucy Simic, as she travels to her father’s birthplace, Bosnia. Along the way, we explore divided cities and the notion of “human nature”, asking the question: what causes a nation to divide, and begin to hate the very people and culture that it used to see at its own? With story, dance, game, music, 360° video, and by casting the audience as characters in the story, internationally acclaimed performance makers bluemouth inc. create a fast-paced, intimate, and thoughtful exploration about nationalism, racial bias and war tourism. An excerpt of Café Sarajevo was shared with sold-out houses as part of the 2018 SummerWorks Lab, where it received honourable mention for the Buddies in Bad Times Vanguard Award for Risk and Innovation. SummerWorks is thrilled to now present the North American premiere of the fully realized work for Toronto audiences.",
  "startDate": "2020-01-30T21:00",
  "endDate": "2020-01-30T22:30",
  "location": {
    "@type": "Place",
    "name": "Franco Boni Theatre - The Theatre Centre",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "1115 Queen St W",
      "addressLocality": "Toronto",
      "addressRegion": "ON",
      "postalCode": "M6J 1J1",
      "addressCountry": "CA"
    }
  },
  "image": "http://progressfestival.org/wp-content/uploads/2019/11/Sarajevo_1400x600-1024x439.jpg",
  "organizer": {
    "@type": "Organization",
    "name": "SummerWorks",
    "url": "https://summerworks.ca/"
  },
  "offers": {
    "@type": "Offer",
    "name": "Single Ticket",
    "price": "25.00",
    "priceCurrency": "CAD",
    "url": "https://tickets.theatrecentre.org/TheatreManager/1/tmEvent/tmEvent293.html"
  }
}
</script>

### Step 4: Copy the provided code and test it 

Open the following URL and paste the above code into the left hand panel of this testing site.

https://search.google.com/test/rich-results/result?id=tf88Kpq3XLAgYEPHLEXcng

Correct any issues. 

Great job, you’ve now validated your structured information and it’s ready to be added to your website.

### Step 5: Paste the code onto your website. See here for more details.



