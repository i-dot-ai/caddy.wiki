This page summarises the design and user research findings from our time spent developing Caddy. It describes the main use cases we found for the product, the key insights from user research and ends with a list of ten additional product features that a team might consider if they were picking up this product for further development, plus some general reflections.

---
## What is Caddy?

Caddy is a tool for creating simple AI assistants that can access information stored in collections of documents and web pages.

Caddy consists of:

1. A chat interface where you can interact with Caddy collections via a RAG-enabled LLM
2. An admin interface where you can create Caddy collections and manage who has access to them

<img width="50%" alt="Screenshot of the Caddy chat interface" src="https://github.com/user-attachments/assets/c7d4df3b-c656-429a-8dc0-fdeb429d3c36" />

_Screenshot of the Caddy chat interface_

<img width="50%" alt="Screenshot of the Caddy admin interface" src="https://github.com/user-attachments/assets/2d1d7b6e-5e45-455b-a878-14a77d39d8cb" />

_Screenshot of the Caddy admin interface_

Caddy is built using the Model Context Protocol, meaning that:
- Other MCP servers can be added to the chat interface
- Caddy itself is an MCP server, so can be integrated into other AI assistants

## Who is Caddy for?

We think that a tool like Caddy might be of particular value to groups of users who share the following characteristics:

1. **The users rely on a shared collection of documents:** Caddy really comes into its own for users who need to regularly and rapidly analyse and synthesise information from a large collection of documents \- for example case studies, standards, guidelines etc. This is especially true if the information isn’t publicly available on the web, where it could be accessed by commercial AI assistants like ChatGPT.

2. **The users are widely distributed:** When users are spread widely across many organisations it makes it harder to serve them using the infrastructure of one of those organisations. A product hosted in DWPs Microsoft environment is not going to be easy for civil servants in Barnet Council to access. This creates a need for products that sit outside the internal infrastructure of one department and that have been designed explicitly to be accessed more widely. 

Because of this, we think that a product like Caddy is well placed to meet the needs of professions like Comms, Policy, HR and Finance, whose practitioners are typically found all over the public sector, and who rely on a mixture of global and local standards, guidelines and case studies.

A secondary use case we saw evidence for was helping customer service assistants give good, timely support to their users. The original Caddy project was a collaboration between i.AI and Citizens Advice for just such a purpose.

## Insights from user research and evaluation

We ran 2 rounds of research with early users of Caddy, most often from the grants application space. Insights may be applicable to other domains, but would need to be validated. Here are some of the main insights from those sessions:

1. Users need tool transparency, including seeing which sources the AI used   
2. Teams have processes for keeping their information and documents up to date, Caddy needs to fit into these workflows to ensure collections remain up to date  
3. Users need to add information about their specific context to get the best from Caddy. Typically this would be done via the chat prompt or document upload.  
4. Collection managers are unclear on their role and use other mental models to fill in the gaps (how it works in other content management systems like [GOV.UK](http://GOV.UK) Publisher)  
5. Some users need archived documents and versioned documents.  Without document versioning, users cannot verify what guidance or information was current at a specific date this is critical for audit trails and historical accuracy  
6. Users need to see the metadata for documents, including creation dates, publication status, and GOV.UK synchronisation details to make maintenance decisions.  
7. Users preferred to interact with a single document collection at a time.  
8. Some admin users would prefer to embed Caddy into the website that hosts their documents, rather than have it exist as a standalone tool.

The Grants Centre of Excellence grants team ran multiple rounds of evaluation testing with their internal users. In the final round a majority of users scored the accuracy and comprehensiveness of Caddy as 4 out of 5\. Scores for usefulness were more evenly distributed but weighted towards the upper end of the scale.

Having said this, hallucinations were still an issue. For example, where the LLM training data contains a definition for an acronym or term that conflicts with one contained in a document it would sometimes use the version from the training data. It might be that with more careful curation of the document collection or system prompt that these kinds of errors can be reduced.

## Future feature development opportunities

This version of Caddy is relatively minimal, and primarily intended to prove the value of the concept. It meets a core set of user needs; allowing users to create and share collections of documents and then access them via an LLM chatbot interface.

During product incubation we often discussed other potentially valuable features. We’ll describe some of these below. These ideas have not been explicitly validated with user research, but could act as starting points for further investigation:

1. **Pre-written prompts for end users:** There may be value in allowing collection managers to specify pre-written prompts that end-users can access in a single click. These could be tailored to the specific topic and purpose of a collection. GCS Assist is an example of a product that already does this for a specific domain (Comms).

2. **Integration with third party chat clients:** The current version of Caddy is available as a single MCP server as well as via a standalone web chat interface. This means it can in theory be rolled to end users via commercial tools like Microsoft Copilot. However, doing this in practice currently requires a lot of effort and technical coordination from IT estates.

3. **Integration with 3rd party document stores:** The current version of Caddy features a built in document management system for managing collections. Some collection managers may prefer to point Caddy at another document store (Sharepoint or Google Drive for example) to avoid the need to create and maintain duplicate documents.  
     
4. **A service wrapper around the product:** To turn a good product into a great service requires the addition of a service wrapper; engagement, onboarding, support, community etc. People’s needs in these regards may differ in different professions and departments, so a more federated model may be required.

5. **A standalone interface for a collection:** Right now, end users will see any collection they have access to within the left navigation of the Caddy interface. Some collection managers may prefer to instead publish a standalone web interface for their collection, providing an experience more akin to that of GCS Assist.

6. **More sophisticated system prompts:** We added the ability for collection managers to customise the system prompt for a collection. Our hypothesis was that this is necessary in order to optimise Caddy for a specific collection. For example, a collection of case studies should probably be used by Caddy differently to a collection of guidance. The system prompt is a place where this difference could be specified, but only if collection managers understand how to write them well \- more work could be done to support them in this.

7. **Global MCP servers:** We identified some potential general-purpose MCP servers that might work best if they were always available from any collection, for example servers that understand government acronyms or can convert responses to British English. Our hypothesis is that users would not need to be aware that these servers were activated, or perhaps only from a settings page.

8. **Usage analytics:** Some collection managers have requested basic, anonymised analytics that would help them understand which parts of a collection are most regularly being cited and what the most common kinds of chat query are. Privacy concerns would need to be adequately addressed here, particularly for the second feature. We also know that people are interested in the environmental impact of AI products, and think there would be value in publishing regular aggregate usage data for the product as a whole.

9. **More sophisticated collection management:** We deliberately built a very simple collection management feature, because we weren’t trying to compete with commercial products like Sharepoint or Google Drive. There may be scope however to extend the current feature set, for example by:  
   1. Allowing collection managers to connect a collection to an external source like a Sharepoint or Google Drive folder  
   2. Allowing collection managers to specify a daily, weekly or monthly update schedule for URL resources in a collection  
   3. Allowing for bulk add, edit and delete actions  
        
10. **How collections are created and managed:**  Currently only the Caddy team can create a new collection. For the product to scale, users need to be able to set up their own collections and invite people to edit them (so that collections don’t become outdated when people move on from their roles).  
    1. Creating a collection for the first time by adding artefacts  
    2. Adding other editors to a collection   
    3. Implementing document versioning. Currently documents are deleted when updated documents are added. This could cause issues where outdated remain in the system and are called upon.

## Further reflections

### 1. Is RAG the new dashboard?

Sometimes, when people say that they need a dashboard, it's more an expression of a feeling that they are not in control. A dashboard might help alleviate this to some extent, but the real work lies in addressing the underlying processes, complexity and disorganisation that has produced that feeling.

It might be the case that the desire for a RAG assistant that sits on top of a large corpus of information is scratching a similar itch. In which case, perhaps there's another strategy; use RAG AI technologies to help content owners and editors improve the quality of the underlying information, so that it can be more easily used, with or without AI mediation.

### 2. Trust and control

It's reasonable to ask whether we might have more impact by focussing on providing safe public sector access to existing, commodity tools like Gemini, Claude, ChatGPT and Copilot.

Two reasons why a bespoke solution might be advantageous relate to issues of trust and control:

**Trust:** Sometimes it's very important that the people using a service trust it, and sometimes that can best be achieved by presenting the service as an official government source of information. A bespoke service can do this.

**Control:** Sometimes it's important that your users all follow the same process and use the same underlying information. A bespoke tool can usefully restrict workflows, prompts and supporting content in a way that might be desirable to business owners or professional bodies.


