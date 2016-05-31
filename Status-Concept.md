**1** **INTRODUCTION**
======================

**1.1** **Document Purpose**
----------------------------

This document is (will be) the result of a solution clarification
sessions. The document aims to provide high-level functional and
non-functional requirements description of the MVP version of the Status
platform.

This document begins by describing the high level objectives of the Ethereum project, and the ideology of the blockchain community at large. A more practical look at Status in it’s first iteration begins at 2.2.1.

This document is for internal use only, and is intended as a resource to help define the marketing messaging Status will employ.


**1.2** **Intended Audience**
-----------------------------

This document is intended for:

**Project Manager:** for scope and change management as well as risk
management.

**Development team:** as a reference for their proper understanding of
the project goals and scope to ensure the correct implementation in code
and architecture that fulfill the requirements provided in this
document.

**Internal stakeholders:**

-   The description of the project is based on Product Owner
    > answers/introduction and Project Manager/Business Analyst
    > understanding of requirements.

-   To understand how the system is supposed to function towards
    > attaining the business value. Also to identify possible changes in
    > the future and enhance the approach.

**External stakeholders (investors, partners, etc):**

-   To provide a written Proof of Concept as a product definition for
    > the verification of potential investors.

**1.3** **Overarching Scope**
-------------------------

History is replete with transformations enabled by new technology that changed the very underpinnings of societal infrastructure. It was the innovation of the Printing Press that spread literature to the masses for the first time in an efficient, durable way, shoving Europe headlong into the original information age, the Renaissance. It was the steam engine that powered the factories, trains and ships that drove the Industrial Revolution. And it was of course the Internet that revolutionized human communicate.

Ethereum represents an entirely new paradigm, and while it’s community is still rather small, in time it will restructure the very fabric of our society. This importance cannot be understated, nor the potential social consequences. The resulting multi-billion dollar market has emerged in just a few short years serves as a testament to adoption intent, and excitement that has been fostered amongst both Fortune 500 companies, and individuals alike.

Ethereum comes at a time when trust in government is at a [sixty year low](http://www.people-press.org/2014/11/13/public-trust-in-government/). Corruption runs rampart [through society](https://www.iaca.int/images/news/2016/Corruption_Perceptions_Index_2015_report.pdf), and a myriad of [public scandals](http://www.nytimes.com/2016/04/04/us/politics/leaked-documents-offshore-accounts-putin.html) only begin to scratch the surface of the systemic problems we face as a species. Naturally, these public outings only serve to villainize the individuals involved, but seldom shed light upon the failures in our systems to protect against the shortcomings of human behaviour.

Thankfully, the blockchain as a immutable, distributed, digital ledger, and more specifically Ethereum, breathes new hope into our future. Providing we embrace this new technology, we can stamp out corruption, and rid ourselves of the shackles of archaic systems stifling civil progress.

Prior to Ethereum, solutions to address these issues weren’t possible. Using Ethereum as the backbone, we can not only create digital currency without a centralised institution controlling it's supply, but also decentralised self sovereign identity without bureaucracy, national and international payments with almost no transactional costs or outdated processes, transparent funds of public expenditure without blind trust in individuals.

Much like the World Wide Web it it’s early days, we are only beginning to scratch the surface of potential possibilities of the Blockchain. Ideas put forward thus far span across nearly every industry, spanning from gambling to transport, and are by no means limited by only finance.

It is crucial to view the Ethereum Project as a whole from a very wide lens in order to truly grasp what Status’ aims to achieve. Status is the first iteration of our vision of what the future will be; Ethereum as the foundation layer of society, in a world where Ethereum makes up the underlying system of societal activity.

Such ambitious projects are never without their challenges. Thankfully, there are an already growing number of highly talented teams exploring Ethereum’s capabilities, and each working on the separate components to actualise these zealous ideals, and in most cases using completely open source licenses.

Status aims to bring together these existing projects built on Ethereum, while adding our own tools to help enable the growth of the entire ecosystem. Status is the beautiful user experience that’s currently lacking, and will make Ethereum part of users’ lives and daily interactions.

**2** **OVERALL DESCRIPTION**
=============================

**2.1.1** **Key concepts.**
---------------------------

In addition to understanding the basics of the Blockchain as a technology, one needs to grasp some of the key concepts that encompass Status’ use cases. Plenty of literature exists to explain each of the follow concepts in greater detail, and the below is an oversimplification.

*Smart contracts* - a piece of code which automates the ‘if this happens then do that’ part of traditional contracts. Computer code behaves in clear, concise ways, and eliminates the linguistic nuances of human languages. Smart contracts are better than traditional contracts, as there are less potential points of contention, distributed, transparent, unalterable, and can be executed in near-real time.

*IoT* - Internet of Things describes the network of physical objects with the ability to transfer data over a network without requiring human-to-human or human-to-computer interaction. In other words, this is the concept of basically connecting any device with an on and off switch to the Internet. As an industry IoT is growing dramatically,
[Cisco’s Forecasters](https://www.cisco.com/c/dam/en_us/about/ac79/docs/innov/IoE_Economy.pdf) put this in the tens of trillions come 2022.

*Autonomous Entities and DApps* - please refer to [Vitalik’s Post](https://blog.ethereum.org/2014/05/06/daos-dacs-das-and-more-an-incomplete-terminology-guide/) on Ethereum’s blog.

*Current Ethereum Use Cases* - An [incomplete list](https://medium.com/@AroundTheBlock_/a-current-list-of-use-cases-for-ethereum-b8caa5807553).

*DApp Browser* - This concept is explained [here](https://www.youtube.com/watch?v=IgNjs_WaFSc) through Ethereum’s desktop app browser ‘Mist’. A layman could view this functionality as a type of App Store which provides the end user with a way of discovering decentralized Apps (DApps). From a developer perspective however, it is a browser, not a store. One can draw some parallels to using [Web Browsers](https://en.wikipedia.org/wiki/History_of_the_web_browser) in the early 90's before a large number of Websites were available to be accessed (similar to Ethereum today), contrasted with present day Chrome which has both a browser and an extensions browser (branded ['Chrome Web Store'](https://chrome.google.com/webstore/category/extensions), similar to Ethereum in a few years from now.

*Trustless Technology* - This concept is explained [here](https://blog.ethereum.org/2015/04/27/visions-part-2-the-problem-of-trust/)

**2.1.2** **The World Status lives in.**
---------------------------

With Smart Contracts on Blockchains - Ethereum, we are creating a new foundation for society where our digital systems, autonomous entities and humans are considered first-class citizens. This foundation is a natural progression as we move into what the World Economic Forum is calling the [4th Industrial Revolution](https://www.weforum.org/agenda/2016/01/the-fourth-industrial-revolution-what-it-means-and-how-to-respond/).

Ten years from now, based on the current exponential trends in technology, the world will evolve into a much different place. This will be a world where the Internet of Things is prevalent in every facet of our lives, and the border between the real world and digital world becomes blurred.

*How do we envision the future?*

Everything you can think of will be operated or accessed from a mobile device (or it’s next form factor - AR in some form).
Doors will lock and unlock themselves for you automatically, and for your friends and family when you're expecting them.
Lights, appliances, and every physical item you own will be connected to the internet.

Road deaths will become a thing of the past, and autonomous vehicles will replace current means of transport. Through more efficient supply chain management, coupled with the advancement of drones, nearly any goods in the world can be delivered directly to your person in under an hour.

Voting in a democracy will be provably fair. Nations and states will become more borderless, and discrimination based on ones background bygone.

Identity will no longer dependent on a governing bureaucracy for issuance, and will be completely self-sovereign. Transparency regarding public expenditure will be a given, not a privilege.

The [growing wealth inequality](https://fortunedotcom.files.wordpress.com/2014/10/pikettyqje.pdf), likely to continue over time due to robotics and technological unemployment will be curbed through Basic Income on the blockchain.

No longer will land rights be stripped away by the powerful, nor their deeds disputed by many. Lawless countries will have a functional legal framework through smart contracts, despite their Governments inability to make their old systems work.

Currency and assets will be stored safely on the blockchain without blind trust in a corporation. The older generation can sleep easily knowing with complete certainty that the assets in their Wills will be distributed to their rightful recipient automatically should they pass.

Energy can be freely traded in a decentralised fashion amongst households in a peer-to-peer fashion, without a monopoly or oligopoly controlling the prices.

Communication will be encrypted, but just as importantly, double standards amongst private communication between the masses, and the powerful few will no longer be lopsided.

Just imagine this world. This is a world where centralised institutions weilding unchecked power over others will have potentially corrupt actions restricted, and the failing of our own human nature can guarded against, in a system that protects civil liberties while maintaining our individual freedom. Our team here at Status wants to play a very small part in realizing these ambitions goals.

Reforming complex systems, and changing the balance of power make sound grandiose to some, and we have no disillusions as to the difficulty of such an undertaking. The reality is, nearly all of this technology is available, and accessible today, but it’s the implementation that’s so very challenging.

Fuelled with [over $1B in VC investment](http://www.forbes.com/sites/jonathanchester/2016/01/21/is-bitcoin-dead-1-billion-says-no/), and the promise of the blockchain, teams from all around the world and helping to propel human progress towards this bright future, and even if only a couple of these goals are met in the near-term, it would have a profound impact on civilisation as a whole.

Ethereum offers objective truth, fair-use to any data or smart contract in it’s network, it offers voluntary and permission-less participation, and it cleanly seperates order from law. These are values we must adhere to.

This first iteration of Status will be years away from this idealistic future, but when this technology is in it’s infancy, one is confined to taking only small-steps in the right direction, and attempt to first tackle the major problems towards implementing the blockchain into all aspects of our lives.

[*http://status.im/*](http://status.im/)

**2.2.1** **Status’ place in that world**
---------------------------

As social creatures, we have an inherent need to communicate.
With the breakthroughs in natural language understanding, conversations in the future will be no longer limited to friends & family, but also autonomous entities and computer applications.

This idea has served as a catalyst for why we are developing Status.

Status is a hybrid instant messaging platform and DApp (distributed application) browser.

It is a tool for more effective communication between both man and machine, utilising the benefits of the Ethereum network. It transcends the idea of encrypted messaging and social payments, by expanding to a platform for distributed applications, to create more meaningful conversations (social smart contracts).

Through DApps, we can replaces the plastic, leather and misshapen metal in our pockets, and integrates those functions into our smartphones.

Through encrypted messaging, users can not only communicate with family, friends and other members of the community, but also to seamlessly offer services,  send payments, trade, and use smart contracts as part of their everyday interactions.

Status comes preinstalled with default DApps we have developed, and will become rich with DApps over time as more Developer's integrate with our platform.
These are a wallet to store your currency, and send payments, and a peer-to-peer Exchange to trade currency locally with other Status Users.

For Developers, Status offers a Developer Program, and makes it easy for DApp developers to be listed in our DApp Browser, and to reach our customer-base without expending resources trying to work out User Interface, Know-Your-Customer or User Acquisition.

It is worth noting Status bears some resemblence to the Chinese messaging giant [WeChat](http://a16z.com/2015/08/06/wechat-china-mobile-first/), which is integrated into the daily lives of over 700 million users.

**2.2.2** **Who will use Status?**
---------------------------

Our focus initially is on the Ethereum community and cryptocurrency community at large, those who already see this world, who understand the concepts behind them, but ultimately everyone who wishes to partake in this society will be using Status. This community is made up of developers and a tech-savvy audience who already see clearly benefits of the blockchain.

We are targeting modern smart phones from today, both iPhone 6 (iOS 9.2+) and Android devices 5.1/6.0+

**2.2.3** **Which geographic targets we are targeting?**
---------------------------

Because Ethereum can be viewed as a new nation unbound by physical borders where participation is voluntary and permission-less, Status must generally work regardless of where we are in the world.

**2.2.4** **What we hope to achieve with Status?**
---------------------------

- The ability to use cryptocurrencies as opposed to fiat, in any setting or context. Status will minimise the barrier of entry to cryptocurrencies.

- A decentralised method of communicating securely, without having to fear others could spy upon your communication.

- Promote the IoT economy, and use Status to control your doors, appliance, and possessions.

- Ultimately, Status will evolve into a palatable mass-market platform/browser that any tech-savvy mobile user can grasp and use. For a first release, however, the focus rests upon engaging the existing community with a compelling product that embraces the over-arching ideology outlined in 1.3.

**2.2.6** **Which customer needs will the product meet?**
---------------------------
**For End Users:**

- The majority of existing applications that use the blockchain are severely lacking in terms of design. Status will create a beautiful user experience.

- A great number of potential customers want to use cryptocurrencies, but the process of acquiring tokens is too confusing and cumbersome. Status will minimise the barrier of entry with our P2P exchange feature.

- Know-Your-Customer (KYC) requirements are tiresome and repetitive. Status will simplify the process, and upon verifying your identity any DApp you use will not prompt you again.

- Users worry about the privacy of their communication, and while many other messaging applications have adopted End-to-End Encryption (see [WhatsApp](https://www.whatsapp.com/faq/en/general/28030015)), very few are fully open source.

- Current methods for sending money to friends and family has unnecessary fees, takes time, and is restricted by borders. Status makes this process free, instant and seamless by facilitating social payments directly from chat.
There are some successful companies already tackling this problem (see [Venmo](http://time.com/3632048/you-asked-what-is-venmo/)), but are generally focused on a single market with its flexibility restricted by old systems.

**For Developers:**

Developers want to focus on building great products (DApps). Instead they are forced to also worry about:

- Government mandated requirements for KYC. ‘Status ID’ removes that hassle entirely by handling this on their behalf.

- Advertising, marketing and user acquisition. Status removes the headache of acquisition, and let real customers determine the popularity of your DApp based on its merit, not ability to advertise.

**2.2.7** **Who are our Main Competitors?**
---------------------------

- [Mycelium](https://mycelium.com/) -
Pros: Well established, p2p exchange,
Cons: Ugly Interface

- [Circle](https://www.circle.com/) -
Pros: Already Established, nice client and interface. Simple core feature-set on the marketing side.
Cons: Currently only Bitcoin and Only payments

- [Echo](http://my-echo.com/) -
Pros: Good marketing / promotion
Cons: Uses Graphene, doesn’t appear to be well-integrated with Ethereum.

- [Coinbase](https://www.coinbase.com/) - Not a direct competitor but the most established and highly valued company within the Bitcoin space.

- [Xapo](https://xapo.com/) - 40M USD Raised by prestigious VC Firms.

**2.2.8** **How can you monetise your Product?**
---------------------------

The core functionality will be, and will always remain free. Status will, however monetise from default DApps, such as P2P Fiat/Crypto Exchange, taking very small fees for such services.

**2.2.9** **How do you plan to distribute the Product?**
---------------------------

**Paid User Acquisiton**
- Initially we will focus on attracting users already interested in cryptocurrencies. Closely monitor cost / loyal user and buy media across FB Ads, Cointraffic, Adwords, DSPs etc
- AB different landing pages, email sequences, notification sequences etc to lower CPI

**Referral Program**
- Offer a financial incentive for users who refer friends to the app and meet certain activation/KYC requirements.

**Community Building**
- We will host events/ sponsor events and meet ups to develop a stronger presence in the community offering free drinks etc
- A Slack / Sub-reddit will be created with an active moderator.
- Twitter and FB page with queued content using Buffer.

**Developer Contests**
- A subset of this community building will be hosting [a contest](http://gtec.berlin/blockchaincontest/) for creating a DApp and give out cash prizes. Developer' must product an open source product and willing to integrate with Status.

**Media Presence**
- We will bring on a videographer and release a series of videos explaining our vision, once the marketing messaging is clearly defined. These videos can be promoted using Youtube Ads. Consider releasing a video demonstrating a world where blockchain in prevalent in all aspects of our lives (a utopian ideal of [this video](https://vimeo.com/166807261) )

- Use Medium or similar and drip feed content and blog posts to build following.

**2.3 Functional Overview**
=============================
**2.3.1** **Key Functionalities**
---------------------------

The key features of Status are as follows:

**Bottom Menu Items**
- Chats
- Discover
- Contacts

**Social Messaging and Payments**
- Message friends and family, with encrypted messaging.
- Group chats and messaging.
- Seamlessly send currency from within chats.
- Sign and execute smart contracts from within chats.
- Browse, store and group contacts (a contact being any user or entity a user chooses to interact with)

Screenshots:
- [Chat List](http://screencast.com/t/Dn4YUfcU9)
- [Chats and Commands](http://screencast.com/t/huTSJgMyde0P)
- [Group Chats](http://screencast.com/t/2dRPGKLQ)
- [Sending Payments](http://screencast.com/t/bFTKtsVS8oge)
- [Commands and Smart Contracts from Within Chats](http://screencast.com/t/3SCMXQe9jJm)

**Discover**
- Discover is a hash-tag based way of connecting with other members and autonomous entities within the community, through their Statuses.
- Users can explore services offered by other members and autonomous entities.
- Users can browse for new DApps they’d like to try out.
- Status makes no distinction between users and DAPPs.
- This feature has *some* similarities to browsing for apps in Google Play, but is not limited to DApps, but also users of the community offering their services.
- If a user clicks on either a user/DApp profile (both have the same layout) they will see a page [like this](http://screencast.com/t/HMZ2hlg2ycFX), and by tapping 'message' the user/DApp will be added to their contacts, and chat list where they can interact with that user/DApp.
- A user can [edit his Status](http://screencast.com/t/sDOhypy8gb) to include hashtags of services he might offer (example #exchange #usdtoeth) and this will be indexed in the Discover feature.
- The list of DApps and Contacts in discover will be populated based on the DApps and Contacts that Users' friends interact with, so the results are based on the users social network.

Screenshots:
- [Discover Home, Tag Search](http://screencast.com/t/xdAJWyHn8hxl)
- [User/DApp Profile](http://screencast.com/t/HMZ2hlg2ycFX)

**Onboarding Process & Console**
- When a user signs up, rather than a traditional on-boarding processes with slides, we will take this opportunity to educate the user on how chats work in Status. Thus, when a user opens Status for the first time, they will be taken to the 'Chats List' which is populated by Status' *Console*, a Chatbot which provides a walkthrough to create the users profile, and verify their identity using Natural Conversation. Please [watch the mockup video here](http://screencast.com/t/bJd1SFuBqAeB).
- After a user confirms their password, and phone number, *Console* will ask the user if they want to confirm their address for KYC reasons, users enter their address into the chat, confirm it's the correct mailing address, and they will be sent a physical letter to the address specified containing a PIN code in the coming days. When it arrives, the user has to re-open the application and enter their PIN code into the Console chat. This letter will also contain a backup of their password.

**KYC / Identity**
- Verify your identity once through our simple process, and no longer be plagued with doing this every time you use a new financial related DApp.
- Create a single, self-sovereign digital identify that can be used across all Ethereum-related DApps.
- *Console* (above) will also be used for verifying a users address information and phone number which will serve as the basis for their Identity.

**P2P / Crypto Exchange (Default DApp)**
- This will be handled through the 'Discover'feature.
- Transfer between Fiat and Cryptocurrency using the P2P exchange marketplace.
- Find local sellers to transfer from Cash to Cryptocurrency, or vice versa.
- See reviews/trust ratings of anyone you trade with.

**Wallet (Default DApp)**
- Store currency in many different crytocurrencies safely and securely.
- Send payments to family, friends, merchants and community-members in a number of currencies, free of charge, and completely borderless.

**Other**
- Users can have multiple profiles, and can switch between them from within the application. Users who want a second/third profile for certain activities may desire this feature for added privacy.
- Screenshots of [Login Screen are available here](http://screencast.com/t/sfXi5xQcnnWQ).

### **2.3.2** **3rd-Party Dependencies**

- Ethereum.

### **2.3.3** **Additional Notes**

- Currently there exists a large amount of overlap between the target audience from an End-User perspective, and Developers who wish to integrate with our Developer Program. But with time our target users will become more general, and the way we market our Developer Program will be quite different to the we market the product itself.

- Status is not limited to financial transactions, and this distinction is an important one to make as it sets us apart from our competitors.

- *“If you think you can have a meaningful conversation with a human, you’ll be able to have a meaningful conversation with an AI in 2029. But you’ll be able to have interesting conversations before that.”*- [Ray Kurzweil](http://www.wsj.com/articles/SB10001424127887324504704578412581386515510)

- The name *Status* refers to a users ability to share their situation, circumstance or beliefs with the world using our application. This ties into the idea of having more meaningful conversations, discovering people and DApps around us. 

- In German, *Status* means state (we are a Berlin based Startup), signifying not just the 'state' of our users, but also the blockchain as a immutable ledger providing the current state of affairs. In English this is also a play on words - 'State-us', as we believe the future of Governance will be build on the Blockchain and digital States will emerge.

- *Console* could potentially be renamed to something more fitting for our marketing message.

### **2.3.4** **Open Questions Section**

**1. Do you plan to develop the Admin feature of the app?**

Simple examples:
As an Admin you would like to change the wording in the app
As an Admin you would like to see stats of the app usage (amount of launching during the day, average session duration, etc)
More complex examples:
As an Admin you would like to moderate the internal DApps (for example the fee of transactions) and the external DApps (to approve connection or disable the already connected DApp).

*We may introduce this feature at a later date, but when we launch, Admin/Developers have the exact same profile as a regular User. If a User adds their DApp URL when they sign up, this profile becomes a DApp. Console can ask this during the onboarding for example 'Are you a DApp developer and want to list your DApp with Status?'*

*A user could also add a DApp later (either as a separate profile, or by switching their existing profile to be a DApp). For example, a user who is offering exchange services in Discover, may choose to build a DApp and switch their User profile to a DApp profile to help automate his/her service.*

**2. Social Messaging and Payments: How does User search and find other Users?**

(it will be some general database or User's contact list will be based on contact list that is stored on the device? Or it will be managed by Ethereum? )

*I added 'Discover' to "Key Functionalities" to explain how this will work. Contact list is stored on the device.*

**3. Verify your identity once through our simple process. Could you please describe the process in general?**

*I added 'Onboarding/Console' and updated 'KYC' to "Key Functionalities" to explain this process.*

**4. Please specify the types of Users if any (not developers)?**

If any user type has sub-type, please, specify it also.
For example, some regular User can be Seller as well as Buyer of currency.
In terms of contracts, as I understood, there are 2 types - Customer and Contractor.

*There are no User types with Status. You have an identifier (your profile), but what you then choose to use our Platform for is completely up to you. In your example - a user can be both a Customer, and a Contractor (or neither).*

*For example, a user may install Status only for messaging their friends, but later realise they want to purchase currency (ETH), but later decide to sell currency too (ETH)*
