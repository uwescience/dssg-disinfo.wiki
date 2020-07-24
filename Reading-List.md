### Intro to disinfo readings:
* Quick intro to terminology used across the field: https://mediawell.ssrc.org/literature-reviews/defining-disinformation/versions/1-0/
* Disinformation as collaborative work: https://dl.acm.org/doi/abs/10.1145/3359229
* How right-wing media shapes the information ecosystem: https://www.cjr.org/analysis/breitbart-media-trump-harvard-study.php
   * (Optional) Full article: https://dash.harvard.edu/bitstream/handle/1/33759251/2017-08_electionReport_0.pdf
* Media manipulation - actors, tactics, motivations: https://datasociety.net/wp-content/uploads/2017/05/DataAndSociety_MediaManipulationAndDisinformationOnline-1.pdf
* What is the harm of disinformation? Thinking about the direct effects of exposure to disinformation vs the second order effects on the public: https://mediawell.ssrc.org/expert-reflections/on-digital-disinformation-and-democratic-myths/


### Technical readings:
* Measuring prevalence of low-quality information: https://arxiv.org/pdf/2004.14484.pdf
* GDI project documentation for topic models:
https://docs.google.com/document/d/1FlmsfYq-KR_WVNMcbauiYHEYOKEPkQgRqE2QtP2M34Y/edit?usp=sharing

Richa: This reading talks about the process that GDI follows for detecting disinformation topics/ articles on coronavirus. It describes the classification model that they developed, its accuracy, shortcomings. It also contains a few visualisations of words that are strongly connected with disinformation and legitimate articles.

* LIME Paper 
https://arxiv.org/pdf/1602.04938.pdf

### Other readings:
* Intro to GDI and the ideas that launched our work (some of this has changed but the core ideas are the same): https://disinformationindex.org/wp-content/uploads/2019/05/GDI_Report_Screen_AW2.pdf
* Short intro to programmatic ad buying: https://www.outbrain.com/blog/programmatic-advertising/

No matter how creative or brilliant the ad, placement is the only way it’s going to be seen by the intended audience. Therefore, buying the best ad space at the best price and targeting it to the right audience, is the whole shakedown, really.

There’s a new media buying kid on the block: programmatic advertising. It is automated, complex and computerized. It is defined as the automated buying and selling of online advertising space. The market for digital advertising space is run by ad exchanges, who operate computerized auctions that bring together both parties of the transaction:
* Advertisers, who want to buy ad space on the internet.
* Publishers, the website owners with digital space to sell.

Programmatic advertising takes the entire process to a new level. It uses algorithmic software that handles the sale and placement of digital ad impressions via ad exchange platforms – in a fraction of a second. Programmatic also incorporates traffic data and online targeting methods to serve impressions more accurately, efficiently and at scale, which means better ROI for advertisers and publishers alike.
How does programmatic ad buying work?
Here’s the programmatic buying flow in a nutshell:
* A person clicks on a website
* The website owner puts the ad impression up for auction (SSP)
* Advertisers offer bids for the impression (DSP)
* The highest bidder wins the ad impression
* The ad is served on the website to the user
* The user (hopefully!) clicks on the ad and converts. 

Despite the many steps involved, this entire process happens in an instant. What’s more, the competing bids are calculated by algorithms and a host of analytics to automatically determine the most cost-effective bid.
For example, if the user who clicked on the website is a strong potential customer for your ad, based on their historical surfing data and online profile, the bid served for your impression will be higher.
Players
Publishers (web-owners with space) use ___Supply-Side Platforms (SSP)___ which are computerized to engage in the transaction. 
Advertisers, who are buyers, use similar ___Demand-Side-Platforms (DSP)___. A DSP enables advertisers to purchase ad impressions on publisher websites, made available via ad exchanges and networks as well as target different audiences, locations, etc. 
There are two types, at least, of programmatic advertising: 
* Real time bidding (RTB) - While static auctions for online ad space involve the purchase of thousands of impressions upfront, RTB enables bidding for individual ad impressions, which makes it much more focused than bulk ad buying.

* Programmatic Direct - When an advertiser buys guaranteed ad impressions on specific websites or from selected publishers. With programmatic direct buying, advertisers can be assured ad space on specific publisher sites, however there is less capability to finetune audience targeting.

Many programmatic buyers use both RTB and programmatic direct to ensure the best digital ad placement mix.

Benefits of programmatic advertising: 
1. reach (multiple ad exchanges/networks, more space on thousands of websites at once, advertisers can advertise at scale at affordable prices and with no extra work)
2. transparency (gives advertisers and publishers real-time access to data about ad placements and activity, which helps to maximize transparency????)
3. targeting beyond CTR (so going beyond click-through rate and increasing conversion rates by being able to target audiences better)
4. Data insights and reporting in real-time (Programmatic exchanges provide access to real-time data and advanced reporting about ad placements and performance, so advertisers and publishers can optimize campaigns quickly and accurately at scale.)
5. Relevancy (Programmatic ad buying gives advertisers access to a massive ad inventory across multiple ad exchanges and networks with a click of the mouse, including premium inventory and private marketplaces with high-quality traffic. With programmatic, advertisers can make sure to maximize the relevancy of their ads for specific targeted audiences and improve ROAS)

In the US, nearly 88% of display ads in 2021 are forecast to be bought programmatically.

Ad Network Examples: Outbrain, Google Display, Video 360




* Managing bias in algorithms that regulate online content: https://link.springer.com/chapter/10.1007/978-3-319-67256-4_32

Richa: This paper talks about how our bias can seep into the algorithm which classifies disinformation. They used data of 100,000 wikipedia comments which have been manually labeled as per their toxicity levels. The researchers wanted to see if the gender of the labeller makes any difference in the label that a comment receives. They found that women on average found the same comment less toxic, also men had more similar scores given to comments than women. The scores given by women were more spread out.

* Brief history of dominant frameworks for thinking about regulating online content: https://misinforeview.hks.harvard.edu/article/content-governance-in-an-age-of-disinformation/

The main ethos made possible by the internet is that virtually anyone, if they have something compelling to say, can gather a mass audience through a snowballing effect. It has also created new monetary, political and reputational opportunities, supercharged by advertising, around optimizing the placement and spread of content for fun and profit. Lawmakers and advocates have called for platform accountability as we start to see to what ends these new tools can be used. 

Currently, platforms are largely help accountable to the extent of limitations established by a framework introduced in 1996 by ___Section 230, or Communications Decency Act (late 1990s)___. It insulates platforms from liability relating to most user content and behavior, unless it’s a criminal act. So, disinformation is not legal grounds for accountability. This framework was developed to reflect priorities from the so-called ___Rights Era___, namely protecting the nascent internet discourse from corporate or governmental coercion. 

However, since then the public opinion of platforms’ accountability has shifted dramatically. What followed is the ___Public Health Era___, where speech protection interests of the Right Era compete in public discourse against concerns relating to concrete and measurable aggregate harms to individuals and institutions, especially corrosive social and political effect of disinformation. This shift in attitudes is in conflict with Section 230 (CDA 230), which in this new light seems outdated and even dangerous. Repealing the act, however, would not be advisable as it still affords protections against restricting free speech. 

The third, most recent era, one of ___Process___, seeks to develop mechanisms for achieving workable compromises among rights, public health and any number of emerging considerations. These mechanisms will need to break from the opaque and inwards-looking content governance models of today. 

Search engines, optimized for user engagement by algorithms, erased the visible distinction between forms of content, mashing together user generated content with professionally published content, thereby flattening the whole landscape and making it more difficult to differentiate the two (you had to before look for user generated content in special places). Platform Indexing brought everything on the same footing. 

One solution under discussion is creating a fiduciary relationship between platform and user where the former takes on the duty to protect and uphold the interests of the user. This would set standards for content governance in terms of the specific dynamics of interest and power in relationships between platforms as content curators and user and content consumers.  This would also force platforms to grapple with defining harms from disinformation. 


### Advanced readings:

* Disinformation domain discovery:
https://arxiv.org/pdf/2003.07684.pdf
* Measuring the behavioral effects of exposure to disinformation: https://bfi.uchicago.edu/wp-content/uploads/BFI_WP_202044.pdf
* Russian tactics: https://dataspace.princeton.edu/jspui/handle/88435/dsp01fb494c31z
* Lifecycle of media manipulation: https://datajournalism.com/read/handbook/verification-3/investigating-disinformation-and-media-manipulation/the-lifecycle-of-media-manipulation
* Understanding the proliferation of disinformation as an active, sociotechnical process as opposed to the “silver bullet” theory that dominated early research on propaganda: https://georgetownlawtechreview.org/wp-content/uploads/2018/07/2.2-Marwick-pp-474-512.pdf
* Text classification with few examples: https://arxiv.org/pdf/2005.08469.pdf

Richa: This reading essentially talks about how labelled data can used to make classifications model better. They start by saying that many algorithms perform well when there is a lot of data however, the challenge comes when we do not have a lot of data to begin with.

They have used an algorithm which is called a Category Builder Classifier. What this CBC does is it will extract extra information/ commonalities from texts which have same labels.

I did not understand 100% of the paper and I will be going back to it again. The CBC model mentioned in this paper is also a part of another paper and I will be reading that as well to make sure I understand the concept completely.

* Exploiting class labels for text classification: https://arxiv.org/pdf/2006.02104.pdf


### Other Readings

#### Facebook Artificial Intellgience. 
“Using AI to Detect COVID-19 Misinformation and Exploitative Content.” Facebook Artificial Intelligence, May 12, 2020. https://ai.facebook.com/blog/using-ai-to-detect-covid-19-misinformation-and-exploitative-content/

This link talks about the method Fb uses detect fake images. It mentions SimSearchNet, a CNN algo developed by Fb for detecting similarity and differences between images.

#### Kompella, Kashyap. “Can Machine Learning Help Fight Fake News?” EContent, September 1, 2017. http://link.galegroup.com/apps/doc/A506604899/AONE?sid=lms.

It is a small article mentioning ML can be used alongside human intervention because the context keeps evolving for fake news.

### Towards automatically filtering fake news in Portuguese
https://www.sciencedirect.com/science/article/pii/S0957417420300257

* This compares different model performance to identify fake news

### Disinformation Detection: A review of linguistic feature selection and classification models in news veracity assessments
https://arxiv.org/pdf/1910.12073.pdf

This has multiple other datasets which can be used for disinformation detection. Summary of what features to use. Two models covered- Naive Bayes and SVM.

### Fake news, rumor, information pollution in social media and web: A contemporary survey of state-of-the-arts, challenges and opportunities
https://www-sciencedirect-com.ezproxy.cul.columbia.edu/science/article/pii/S0957417419307043

This paper has links to multiple datasets researchers have used for fake news detection. Also, feature engineering done by different researchers. Also, about different NN techniques.


### Detecting click-bait headlines ###
https://degravek.github.io/project-pages/project1/2017/04/28/New-Notebook/

https://www-sciencedirect-com.ezproxy.cul.columbia.edu/science/article/pii/S1877050918318210 - This paper is about developing a Logistic Regression model using WEKA classifier which classifies click-bait headlines.


### Reading group articles for July 24, 2020

1. Richa's suggestion for Reading: [Fake News Detection using Bi-directional LSTM-Recurrent Neural Network.](https://www.sciencedirect.com/science/article/pii/S1877050920300806) 

2. Maya's suggestion for journal club #2: [Fake News Early Detection: A Theory-driven Model]
(https://dl.acm.org/doi/pdf/10.1145/3377478)

3. Hope's article suggestion: Measuring and Mitigating Unintended Bias in Text Classification
https://storage.googleapis.com/pub-tools-public-publication-data/pdf/ab50a4205513d19233233dbdbb4d1035d7c8c6c2.pdf

4. Kseniya's suggestion:
* Truth of Varying Shades: Analyzing Language in Fake News and Political Fact-Checking
https://pdfs.semanticscholar.org/91d1/ba781f80253597e91c0c4ae8acd8a6e06669.pdf?_ga=2.38106404.683966833.1595520594-1681988685.1595520594
https://homes.cs.washington.edu/~hrashkin/factcheck.html

* Improving Generalizability of Fake News Detection Methods using Propensity Score Matching
https://arxiv.org/abs/2002.00838



----
https://public.oed.com/blog/corpus-analysis-of-the-language-of-covid-19/
This link has time trend of the words used in reference to Coronavirus. This can be used as a reference check.
