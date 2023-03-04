An open source handbook for the performing arts.

March 3, 2023

This document was edited using the assistance of GPT-3

# I. Intro
## Purpose and Scope

The goal of this document is to explore what information software applications are looking to consume about the performing arts industry and to examine how arts organizations might improve sharing this information in digital environments through adoption of information representation frameworks. To do so, we'll explore one of the most popular frameworks out there, Schema.org, and look at some of the challenges and opportunities that it presents. We'll then present an overview of a new information representation framework called a Mid Level Ontology for the Performing Arts (MiLOPA) which has been developed by the PAIR-CG as a core for future work to build from.

The performing arts industry is facing an increasing demand to present their offerings in a way that is easily discoverable and understandable to audiences. We see this as audiences are increasingly moving to find work online (on social media) and to buy tickets digitally (using ticketing software). In order to make information shared in digital environment more useful, it needs to be optimized for different technologies such as search engines, recommender systems, and computational AI tools that use language models. However, this can be a challenging task for many artists and arts organizations that may not have the necessary resources or know-how to create and share structured information effectively.

In this guidebook, we'll provide an overview of the types of information that search engines and recommenders are looking to consume, and to offer practical advice on how performing arts organizations can improve both creating and sharing this 'structured' information within digital environments. By doing so, the handbook aims to be a starting place for organizations to learn more about how to adopt tools and techniques for improving their discoverability in a digital context.

This handbook is intended to be a resource for any stakeholder in the performing arts, regardless of size or location. It is open source, meaning that it is freely available for anyone to use, reproduce, or adapt for their own needs. We hope that this handbook will be a valuable tool for you, and encourage you to send any thoughts or feedback to the authors. We also welcome you to join the [PAIR-CG](https://www.w3.org/community/pair-cg/), which is an open and public group through the W3C.

# II. Background and Context

## What is Structured Data and Metadata?

Structured data is a way of organizing and providing additional information about a web page or document in a standardized format that can be easily understood by machines. It's one of the most important strategies performing arts organizations can take to improve discoverability in digital environments. This is because it can be used to help search engines and other applications such as computational AI tools (think GPT-3, BERT and RoBERTa) to understand the content and context of a web page or document, and to extract relevant information from it. 

Structured data can be added to a web page using an information representation framework such as Schema.org, a collaborative effort by major search engines to create a standard vocabulary for structured data. This framework defines a set of properties and types that can be used to describe various types of information including events and reviews.

By adding structured data to a web page, search engines can more easily identify and categorize the content, which can improve its visibility and discoverability in search results. 

For example, if a performing arts organization adds structured data about an upcoming event, computational language models, search engines and other applications can use it to display rich and dynamic answers to search queries, including the date, time, and location of the event. Rather than providing a list of web pages to the user, the application could potentially answer the search query directly in search results or in a chat conversation. The growing demand for this information is the reason why it is more important than ever for the performing arts sector to adopt robust strategies for structuring content and governing it's use. 

Imagine this potential user interaction in the latest version of the search engine Bing, which has been enhanced with a computational language model: 

1. a user asks: "What are the top 3 performances happening in Toronto this weekend?" 
1. The search engine replies with 3 of the most popular upcoming performances.
1. The user refines their search and says "I'm only interested in musical theatre"
1. The results are adjusted. 
1. The user says "How will I know if I'll like it?"
1. The search engine replies with a summary of user and critic reviews for the recommended piece.
1. The user clicks on the thumbnail image for the show that interests them most and buys a ticket.

## What are Computational Language Models? 

AI Language models have recently exploded in popularity and usage. In essence, they are trained on a large set of text data to provide word predictions. They can be used to answer questions, provide information, generate text, engage in conversations, and perform various language-related tasks. They can also be integrated into various applications, such as chatbots, voice assistants, virtual agents, and other natural language processing systems, to enhance their language capabilities and provide a more intuitive and personalized user experience.

In addition to generating text, they can also be used to write code. Experimentally, we've been exploring how to use GPT-3 as a tool for arts organizations to structure their event information effectively. Included is a case study on this experiment, which was successful in outputting effective structured information for an event. 

These are powerful tools, but it is important to note that the current state of the art language models are closer to a parrot than a human and still require much oversight and intervention to ensure accuracy and consistency. It is also important to carefully consider the ethical and legal implications surrounding their use and impact on the performing arts sector.

## Well-known computational language models

- **GPT-3 (Generative Pre-trained Transformer 3):** GPT-3 is a language model developed by OpenAI that uses deep learning to generate human-like text. It is currently one of the largest and most powerful language models available, with 175 billion parameters.
- **BERT (Bidirectional Encoder Representations from Transformers):** BERT is a language model developed by Google that is pre-trained on large amounts of text data and can be fine-tuned for various natural language processing tasks, such as text classification, sentiment analysis, and question answering.
- **RoBERTa (Robustly Optimized BERT approach):** RoBERTa is a variant of BERT developed by Facebook AI Research that uses a larger pre-training corpus and longer training time to achieve better performance on a range of natural language understanding tasks.
- **ALBERT (A Lite BERT):** ALBERT is a more computationally efficient version of BERT that uses parameter-sharing techniques to reduce the number of parameters needed for training while maintaining high performance.
- **T5 (Text-to-Text Transfer Transformer):** T5 is a language model developed by Google that can be fine-tuned for various natural language processing tasks, such as translation, summarization, and question answering, by framing them as text-to-text tasks.

These models have been widely adopted by researchers, developers, and businesses for a range of natural language processing tasks and are continually being improved and refined. As previously mentioned, Bing (owned by Microsoft) has already integrated a version of their language model into the search engine, leading to a more conversational interaction with information. As the company states: "Get answers instead of being overwhelmed by options. Bing looks at search results across the web and summarizes responses to your specific questions and needs." - Bing 2023

## How do Computational Language Models intersect with the performing arts sector?

This technology is having overwhelming impacts on many aspects of society including the arts and culture sector, both creative and administrative. However, for the scope this handbook we’ll only be looking at the the more administrative side of event management. 

It's also important to note that like all new things, it's important for us as to ask critical questions about how this technology is being created and it's potential impacts on the performing arts sector, and on us as artists and arts and culture workers. 

Some areas that computational tools can impact (and which require critical research and thought leadership) include:

- Cultural Analytics: a field that uses computational tools and techniques to analyze cultural data, such as literature, music, art, and social media. It combines methods from the humanities, social sciences, and computer science to gain insights into patterns and trends in cultural production, dissemination, and reception.
- Text Classification: A language model can be trained on a large corpus of text about performing arts events, such as show descriptions, reviews, and other relevant information. The model can then classify the text into different categories, such as theater, dance, opera, or comedy.
- Sentiment Analysis: A language model can be used to analyze the sentiment expressed in reviews of performing arts events, such as how positively or negatively the events were received. This information can be used to make recommendations to audiences based on their preferences for positive or negative events.
- Personalized Recommendations: A language model can be used to generate personalized recommendations for audiences based on their preferences, past behavior, and other relevant information. For example, if an audience member has previously shown an interest in musical theater, the model could recommend musical theater events that are currently available. 
- Translating performances: Language models can be used to translate performances for audiences that speak different languages. For example, a language model trained on multiple languages can be used to provide real-time translation of performances, making them accessible to a wider audience.
- Emotion recognition: Language models can be used to analyze audience emotions and tailor performances accordingly. For example, if an audience member is feeling sad, a language model could suggest a more uplifting performance or activity.
- Script Analysis: Language models can be used to analyze scripts and provide recommendations to audiences about whether it will be a good fit for their interests.
- Predictive Analytics: Language models can be used to analyze audience data and make predictions about future performances. For example, a language model could predict which performers or productions are likely to be popular based on audience demographics and past performance data.

These are just a few examples of how language models can impact the performing arts sector. The possibilities are vast, and as language models continue to improve, we can expect to see a variety of innovative applications. 

As advancements in the identified fields progress, the need for structured information that computation tools can train on and consume is more important than ever. Despite the growing need, the performing arts sector has been slow to adopt structured data (although signs of change are underway). This is likely due to the significant challenges around the adoption of structured data. Many organizations lack the resources or technical expertise to implement sophisticated data management systems, and there can be resistance to change among staff and stakeholders. In addition, the highly creative and unpredictable nature of the performing arts can make it difficult to apply structured data approaches to some areas such as categorizing genre or creative material.

Overall, while there is still much work to be done, the performing arts sector is slowly but surely recognizing the value of structured data and taking steps to adopt it in their operations. It is our hope that new computational tools will provide not just incentives but also the simplicity to make structuring information easy and feasible.


## Ethical Considerations

When adopting computational tools such as GPT-3, the arts and culture sector should carefully consider several key ethical considerations. Firstly, we need to ask how these tools are contributing to the creation or perpetuation of harmful stereotypes, biases, or discrimination and how this can be avoided. This may involve careful review of the data used to train the models and regular monitoring of its outputs. For this to be possible more collaboration with the developers of the technologies is needed.

Secondly, users must ensure that the use of such tools does not undermine the creative agency and autonomy of artists, particularly those who may not have access to or be comfortable using such technology. With this in mind, artists and creatives should play a role in building representational frameworks that centre the artist's voice, and which play a role in their governance and development. 

Finally, users must consider issues of ownership and control over the data used to train the tool and the outputs it generates, particularly in cases where intellectual property rights may be involved. 

Addressing these ethical considerations will be critical to ensuring that the use of computational tools in the performing arts sector is both responsible and sustainable now and into the future.

## How can the arts sector share information with language models in the most effective way?

The best way to share information with language models would be through data collection and sharing. This is because language models rely on large amounts of high-quality data to learn and improve. The arts sector would benefit from considering collecting and organizing data related to performances, audience feedback, scripts, and other relevant information in a structured and consistent manner. Efforts for this are already underway by many organizations, including the Canadian initiative [http://kg.artsdata.ca/](http://kg.artsdata.ca/) http://kg.artsdata.ca/

The goal of data structuring is to make the data more usable (or reusable) for specific analysis or application. For example, in the context of a database, data structuring might involve organizing data into tables with clearly defined columns and relationships between the tables. In the context of a spreadsheet, data structuring might involve organizing data into rows and columns with appropriate headers and formatting.

Structuring data through formal representational frameworks, such as ontologies, can provide additional benefits beyond just making the data more usable for specific analysis or application. Ontologies are formal frameworks for representing knowledge and information in a structured and organized way, and they can help to standardize the terminology and concepts used to describe data. By using ontologies to structure data, it becomes easier to share and integrate data across different systems, and it enables more sophisticated analyses that can draw connections between different pieces of information.

For example, in the arts sector, an ontology might be used to define standard terms for different types of performances, such as concerts, cabarets or immersive experiences. This would enable data to be collected and organized in a consistent way across different venues and organizations, making it easier to compare and analyze trends in audience attendance, ticket sales, or other metrics. Additionally, ontologies can be used to represent relationships between different types of data, such as the relationships between performers, directors, and productions.

Overall, structuring data through formal representational frameworks can provide a more comprehensive and sophisticated approach to data collection and analysis, enabling greater insights and opportunities for innovation within the arts sector.

## Why is structured information necessary? Can't language models just use the text from my website, without structuring it?

While unstructured text information (E.g. the text on a website) can still be useful in some cases, structured information is often necessary because it allows for more efficient processing, analysis, and storage of information.

For example, in the case of recommending performing arts events to audiences, structured information can help to simplify the process by organizing information into specific categories, such as show name, type of performance, location, and date. This makes it easier to compare different events and recommend events that are most relevant to the audience based on their interests and preferences.

Unstructured text information, on the other hand, can be more difficult to process and analyze, as it may contain irrelevant information, inconsistent formatting, or be difficult to categorize. Just imagine trying to share the door time for a show without any standardization. The time say 7:00pm - but what timezone is it in. By standardizing the time format it becomes possible for computational tools to use the information to make accurate and relevant recommendations to audiences.

In summary, structured information is often necessary because it allows for more efficient processing, analysis, and storage of information. 

## Existing Representational Frameworks

The best representational frameworks to use for structuring event information are those that are supported by search engines and other applications. The most widely used framework for representing event information is Schema.org, which provides a set of types and properties for describing events, venues, performers, and related information.

Schema.org is supported by major search engines, including Bing, Google, Yahoo, and Yandex, as well as by other applications and services that rely on structured data. This means that by using Schema.org markup to structure your event information, you can improve the visibility and discoverability of your events across multiple platforms.

In addition to Schema.org, there are many other frameworks which can be used, such as RDFa and microdata, to structure event information. However, these frameworks are less common and may not be supported by all applications and services. 

Here is a list of additional frameworks for consideration:
 
*     EDMO: [http://www.edmo.eu/](http://www.edmo.eu/)
*     CIDOC-CRM: [http://www.cidoc-crm.org/](http://www.cidoc-crm.org/)
*     RDA: [https://www.rd-alliance.org/](https://www.rd-alliance.org/)
*     IPTC: [https://iptc.org/standards/](https://iptc.org/standards/) 
*     MARC: [https://www.loc.gov/marc/](https://www.loc.gov/marc/)
*     ECLAP: [https://pro.europeana.eu/project/eclap](https://pro.europeana.eu/project/eclap)
*     DCMI: [https://dublincore.org/](https://dublincore.org/)
*     VRA Core: [https://www.loc.gov/standards/vracore/](https://www.loc.gov/standards/vracore/)

Overall, Schema.org is currently the best option for structuring event information for the purposes of user discoverability, as it is widely supported, easy to implement, and offers a comprehensive set of types and properties that cover many aspects of event information. For this reason, we'll be focusing on this framework within this handbook, in addition to discussing our newly developed framework, MiLOPA.

## Key challenges and limitations of current frameworks

Schema.org is a collaborative community-driven project aimed at providing a standardized vocabulary for describing structured data on the internet. One of the most popular and widely used types of structured data on Schema.org is the event schema. The event schema allows website owners and developers to provide search engines and other applications with detailed information about events, such as concerts, festivals, conferences, and sports matches. By using the event schema, website owners can ensure that their event information is displayed accurately and prominently in search results, making it easier for people to find and attend events.

The event schema includes a wide range of properties, including the name of the event, its location, start and end times, ticket prices, performers or speakers, and other relevant details. 

While Schema.org provides a useful framework for representing performing arts information, there are gaps and limitations in its coverage. Some of the areas or gaps where Schema.org can be improved for representing performing arts information include:

1. Discipline Coverage: 
Coverage of performing arts disciplines: While Schema.org includes some high level performing arts disciplines, such as music and theatre, it does not have as complete coverage of disciplines such as circus arts, magic, puppetry, performance art or puppetry. It also doesn't cover subdisciplines. Additionally, the framework is not able to cover the complexities for how disciplines are often combined within a work, in the case of interdisciplinary or transdisciplinary works. 

2. Accessibility Information 
Schema.org provides some support for accessibility-related information, but the coverage for performing arts accessibility is not extensive. For example, there are some properties such as accessibilityFeature that can be used to describe certain accessibility features of a venue or event. However, there are no specific properties to describe accessibility features that pertain to the performing arts, such as audio descriptions, accessible seating, relaxed performance details and more.

3. The Artistic Process: 
Schema.org includes some properties that can be used to describe parts of the artistic process. However, it does not have a specific set of properties or classes dedicated to representing the entire creative or artistic process from ideation to presentation and post-presentation. Additionally the outputs and outcomes of the artistic process would benefit from additional conceptualization.

4. Detailed Content Information
Granularity of performance information: Schema.org provides a way to represent basic information about a performance, such as the performers, location, and time. However, it does not provide a way to represent more detailed information about a performance, such as the movements or sections within a dance or the different acts within a play. This information is particularly important for recommender engines and systems.

5. Ticketing and pricing information: 
While Schema.org provides some basic properties for representing ticketing and pricing information, there is a need for more specific and detailed properties for representing different ticket types, pricing tiers, and discounts.

6. Collaborators and contributor roles: 
Performing arts productions often involve a range of collaborators and contributors, such as composers, directors, designers, and technicians. Schema.org currently does not have a way to represent these types of collaborators and their roles in a production.

7. Representing complex relationships: 
Performing arts productions often involve complex relationships between multiple entities, such as performers, directors, producers, and venues. Schema.org does not currently provide a way to represent these relationships in a standardized manner, making it difficult to accurately represent the full scope of a creative team on and off stage.

8. Historical information: 
Many performing arts organizations have rich historical data about past productions, performers, critical reviews and venues. Schema.org does not currently provide a standardized way to represent historical data, making it difficult to integrate this information with current data and provide a comprehensive view of the organization's history, or upcoming events.

9. Creative Rights
Some gaps exist when it comes to representing Creative Rights, particularly around the areas of royalties and licensing. One potential gap is the absence of specific properties to represent the terms of licensing agreements, such as the duration of the license, the permitted uses of the work, and the royalties or fees paid to the copyright holder. While some of this information can be conveyed using the "offers" and "price" properties, there is no dedicated property for representing the terms of a license agreement. Another gap is the absence of a property to represent the rights of attribution and integrity, which are important components of many Creative Rights regimes. There is also a lack of specific properties to represent the different types of royalties that may be associated with a work, such as mechanical royalties (reproduction and distribution of musical compositions), performance royalties, and synchronization royalties (for use of musical compositions in television shows, films, commercials, video games, and other visual media). 

10. Representing non-textual data: 
Performing arts productions often include non-textual data, such as images, audio, and video. While Schema.org provides some support for these types of data, there are still limitations in its coverage, particularly when it comes to representing complex relationships between different types of media.

Overall, while Schema.org provides a useful framework for representing performing arts information, there is still a need for more specific and detailed properties and types to fully capture the nuances and complexities of the performing arts domain.
 
To address gaps and opportunities within existing frameworks, including Schema.org, the Performing Arts Information Representation Community Group (PAIR-CG) was formed through the W3C. The group has worked to develop an initial information representation framework which represents complex concepts in the performing arts domain, and which provides a mid-level framework for future work to build upon.

# Rationale for developing a new representational framework

MiLOPA (Mid-Level Ontology for the Performing Arts) is a proposed framework for representing information about live performing arts. The need for such a framework arises from the fact that existing standards and systems are not fully equipped to handle the complexity and diversity of information in the performing arts domain.

MiLOPA has been designed to address the specific requirements of the performing arts industry, which often involves the coordination of multiple stakeholders, including artists, producers, venues, and audiences. It aims to provide a framework to capture a wide range of data, including artistic and technical details, historical and cultural context, and audience and marketing information.

MiLOPA is an open, community-driven framework, which means that it is being developed with input from a range of stakeholders, including artists, producers, venue operators, and researchers. By leveraging the collective expertise and knowledge of these stakeholders, MiLOPA aims to create a framework that can act as a robust foundation relevant to the needs of the performing arts community.

Overall, the development of MiLOPA is motivated by the need to improve the management and accessibility of performing arts content, and to ensure that it can be effectively shared and preserved for future generations. By providing a standardized and comprehensive framework for representing performing arts information, MiLOPA has the potential to drive innovation and collaboration in the performing arts industry, and to enhance the experience of audiences worldwide.

# Overview of MiLOPA
The Mid-Level Ontology for the Performing Arts (MiLOPA) was developed by the PAIR-CG. MiLOPA’s contribution is providing clear, formal definitions for complex concepts and properties. The representational framework is made available using the formal structuring mechanisms of the Ontology Web Language (OWL), which provides an appropriate, Web-compatible approach.

We will sometimes refer to MILOPA as a language for describing performing arts knowledge, reflecting the fact that it provides a standard vocabulary that can be used (together with the other aspects of the OWL) to create descriptions.

In what follows, we will motivate the framework with sample tasks that it is designed to support. The ontology is an evolving thing that continues to make connections to other development efforts, such as those building ontologies of time, schedules, resources, etc.

The intent of this framework is not to introduce a tool to enforce rigid linguistic constraints in everyday communication in the performing arts. MiLOPA is intended, rather, as a framework that can be used to reduce ambiguity in communication and which can be computer-interpretable. It is for this reason that new or modified words have generally been used in the framework to name classes and properties. This was done to reduce the friction around word choice. 

For example, in the performing arts, people often use the word ‘production’ with various meanings, and it can be a loaded term. Take for example: 

_Did you see that amazing production of Controlled Damage by Andrea Scott?_
_What production elements (costumes, set, props) did you like most?_

The word _production_ requires disambiguation in these two instances. Rather than using a different word in each case, MiLOPA has two different classes that can be used to disambiguate the two meanings. Using MiLOPA to achieve this, the two usages could be clarified like so:

_Did you see that amazing production [pair-cg: PERFORMANCE_WORK] of Controlled Damage by Andrea Scott?”_
_What production elements [pair-cg TANGIBLE_REALIZATION_ELEMENT] did you like most?_

The MiLOPA ontology is not provided as an extensive resource of terms that can be used for all possible instances. Rather it has been constructed as a selection of **mid-level concepts chosen for their potential as a foundation or base that future work can build off of**. 

This is why common concepts such as a show’s ‘door time’ or 'duration' are not present in this ontology. Instead, this ontology has focused on disambiguating higher level concepts in the domain, such as separating that which is performed from the performance itself. Entire branches, or nodes as they are called in this work, have been indicated for future development.

Additionally, there are many contexts for creating an ontology. This ontology was created specifically for the context of sharing information in the performing arts domain. There are many use cases for the sharing of information, such as promoting a show on a website, archiving a show in a repository, or having a show appear in a search engine query. The intent of MiLOPA is to facilitate the management of information, including publishing, storing and retrieval.

## How the new framework differs from existing frameworks

MiLOPA, differs from existing frameworks in a number of ways:

* Mid-level granularity: MiLOPA strikes a balance between the high-level and low-level ontologies. It provides a mid-level granularity that makes it easier to describe and compare works of art, while providing a foundational layer for future work to build from. This approach allows the framework to be more flexible and easier to use over time, while still providing enough detail to be useful.
* Formal structure: MiLOPA is built using the formal structuring mechanisms of the Ontology Web Language (OWL). This provides a standard way to represent and share information, making it easier to use and integrate with other systems.
* Task-oriented: MiLOPA has been designed with specific use cases in mind. It is task-oriented and provides a set of tools and concepts that can be used to achieve specific goals, such as search, discovery, and archiving.
* Non-prescriptive: MiLOPA is a non-prescriptive framework, meaning that it does not enforce any particular way of thinking about the performing arts. Instead, it provides a set of tools and concepts that can be adapted to suit the needs of different users and applications.
* Collaborative: MiLOPA is a collaborative framework that is open to contributions from the performing arts community. This means that it can evolve and improve over time as more people contribute to its development.
* Overall, MiLOPA represents a significant departure from existing frameworks. By providing a mid-level granularity and a task-oriented approach, MiLOPA can be applied to a wide range of use cases.

## Accessing The Framework 

The technical MiLOPA framework is available for use here: [URL PENDING]

# IV. Implementation and Adoption

Practical considerations for implementing the new framework.

MiLOPA is not yet widely adopted. This presents a few limitations including:

* Lack of support: A new framework may not have a large user community, which means that there may be limited support available when it comes to debugging or solving problems.
* Limited documentation: With a new framework, there may be limited documentation available, which can make it difficult to learn and use effectively.
* Fewer resources: A new framework may not have as many third-party resources, such as plugins or extensions, which can limit its functionality.
* Uncertainty: A new framework may be subject to changes or updates as it matures, which can make it challenging to plan for long-term development projects.
* Risk: When adopting a new framework, there is always a risk that it may not gain widespread adoption, which can lead to its eventual demise, leaving developers with code that is difficult to maintain or migrate to a different framework.

To address these limitations, events can be marked up using more than one framework. However, it is important to ensure that the markup is properly structured and does not conflict with each other. It is also important to note that using multiple frameworks can increase the complexity of the markup, which may make it more difficult to maintain and update in the future. Therefore, it is recommended to use a single, well-established and widely adopted framework whenever possible, and only use additional frameworks such as MiLOPA as necessary to address specific limitations.

# V. Conclusion

We hope you found this Open Source Handbook a valuable starting place to explore the future of representational frameworks in the performing arts. By utilizing structured data and metadata, organizations can make their content more discoverable to a wider audience. In addition, the use of computational language models, such as GPT-3, can assist in structuring event information and automating tasks related to event management. 

As the digital landscape continues to evolve, it is essential for performing arts organizations to stay up to date with emerging technologies and best practices in order to remain competitive and effectively engage with their audiences. 

We invite more arts organizations and artists to get involved with these efforts, to ask questions and to challenge the possibilities of information sharing and reuse in the domain.

# VI. Contributors

Acknowledgements of the individuals and organizations that contributed to the development of this Open Source Handbook.

We acknowledge the support of the Canada Council for the Arts. 

A special hank you to the entire PAIR-CG membership, without whom this work would not have been possible. 

# VII. Additional Content

Resources:
[Codelabs on adding Structured Event Information](https://codelabs.developers.google.com/codelabs/structured-data/index.html#0)
