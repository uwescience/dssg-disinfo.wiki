| Fellow      | Facilitates/Takes Notes |
| ----------- | ----------------------- |
| Kseniya      |        |
| Maya   |          |
| Richa   |         |
| Hope   |   X     |


# July 2, 2020 Meeting Notes

Action items:
* Dirty data discussion/ duplicates 
* Need to assess the negative data too, might be dirty in a different way 
* Manually vs. automatically labeled – can this be a column in the data?
* Github Repo – platform going to use
* Who target user? 

1.	Cleaning process/ scraping process/

a.	Microblogs not just articles
b.	What is the unit of analysis? Is it: sentences? Paragraphs?
c.	Maggie: no robust solution
d.	Manual article cleaning of article text
e.	Looking across domains



# June 30, 2020 Spotlight Meeting Questions

Bryna 

Ask for a label between manually and automatically scraped articles – might test model separately. 
Ask Ben Decker for a label for whether something was scraped/

 is the distribution bimodal? 
 how often did they read a bunch of articles /review them/and how many are bad? 
 do you ever un-label domains? Do you re-evaluate them? 
 86 out of what? What is the percentage? 


Q: the frequency of key words comparing positive versus negative sites demonstrated that some key words show up on both sites. so do you envision your sentiment analysis looking at a longer text like sentences, clauses, paragraphs, etc.?
 Naïve Baes model 

Q: I’m curious if the article database / metadata includes tracking of hyperlinks (both to and from the article in question)
Are there links inside of the articles? Look into this. There has been a web-link pattern research we might 

Q: I’m curious to see how these results may differ if you just use article titles from the homepage of each of these websites. Not sure if this is too simplistic but I definitely recognize when a title seems “click baity” and could translated to your AN. But if you do some type of analysis based off of this it could confirm the overall DI rating you have for that website Also curious if article duplication has any correlation with being a  “bad” article? (Aka are bad articles more likely to be “bad”)  What are you doing with these duplicates?
A: Titles should be treated as its own feature in the model 

Q: Timing Metadata
A: Working on it 

Q: Are duplicated correlated with dataset? Look into duplicates more closely 

Q: How do you measure distance in space from articles that are kind of identical? 

Q: Do we know if the whales in the dataset (Infowars, Epoch Times) use the same narratives/words as smaller websites?—Timing data can also influence the word choice? 

This model is going to be used as software to help identify articles. Ask Emmanuelle about what advertisers are looking for? Article level data? Domain level data? How different data can get plugged into different places? 

# June 26, 2020


Reproducibility Lecture with Valentina 
1.	What license do we have? How to look this up on GIT? 
2.	Should we use a folder template? 
3.	DVC service for version control for machine learning? This keeps track of analysis and derivatives. Consider this. 
4.	Should we have Colab?
5.	Combining notebooks. Mybinder.org
6.	Did people understand virtual environment compiling? 
8.	Requirements.docs.txt  we should have this where we keep all of the packages used 
9.	Docker File – consider this?

Vaughn
We should avoid pushing notebook, so (.gitignore) should include .csv
We should also create our own private branch, get someone to review it before you push it 

Use SecretGist  use this for jupyter notebook

Question for Emanuele

1.	How exactly do advertisers, ad tech companies and platforms fund disinformation? 
2.	What incentive is there for brands/ad tech/platforms and agencies to trade-off profit vs. defunding disinformation? 
3.	How exactly do advertisers, ad tech companies and platforms fund disinformation? 
a.	What are the other players involved?
b.	What incentive is there for brands/ad tech/platforms and agencies to trade-off profit vs. defunding disinformation? 
i.	And do these incentives differ across players?


# June 25, 2020

**Agenda**
1. How should we hand-off the project to GDI?
2. Ask them to look at the charter and give comments. 


# June 24, 2020

*Action Items:*
1. **each member needs to create a folder under Data Analysis for their own exploratory analysis**
2. **Prepare questions ahead of time for Decker and give it to Lucas. Ben’s expertise is about narratives, disinformation, etc. Look up some reporting that he has done. He also works for NYTs, so that might be helpful (“Tracking small towns across America on Antifa”). BY MONDAY.**
3. **Come up with ad/tech questions for Emanuele (What are companies currently doing about brand safety? How is keyword blocking being used?) BY TUESDAY.** 
4. **Schedule a meeting to review the charter with the rest of the team June 25, 2020.  let people know to comment on charter (as opposed to editing things directly)  **
5. **Have a code walk-through for our team once we commit our code to GitHub 25 June, 26 June** 
6. Set up time to go over the readings 
7. Explore GitHub Projects (this can be integrated with the Issues on the Repo) 
8. Daily 15 minute check-in with Data Scientists 

Richa:
	GDI reading 
	Started exploring 
	Same article has different urls, so there are duplicates; sometimes the domain creates a new url for the same article. This is an issue that’s been present for a while. The dataset was create before they developed that fix. So, we need to remove duplicates.
o	Developing a reliable method for identifying and removing the duplicates would be great
o	Otherwise, we can rely on developers to filter a new dataset 

 Used drop_duplicates in pandas 
o	The data has a lot of special characters 
o	There are a couple of articles not in English language 
o	Is there a reliable translator? In the sample we have 14 non-English articles 

Hope: 

o	Contextualizing the articles (this is in relationship to Kate Starboard’s paper of Collaborative effort behind disinformation). Tailoring of disinformation is done to target a specific demographic. Who is the audience? How can we approach the text given target audience?  

Maya:
	 working on tutorials 
	 need more time to synthesize the articles 
	 did a little research on deep learning/networks 

Kseniya:
	 Did some tutorials, did some readings

Spotlight (Friday meeting) 

Guidelines:

•	We don’t want this to be merely a status report.
•	We don’t want you to fill time for the sake of filling time. We are setting aside an hour for each team to be “in the spotlight” so that there is enough room to provide context for the discussion, but you do not need to use the entire time allotted to you if it’s not necessary. And you definitely should *not* use the entire hour to present. Shooting for 15-30 minutes of presentation and saving lots of time for discussion is ideal. 
•	These do not need to be formal or polished presentations. Take the time needed to bring outsiders up to speed on what you’re doing, but know that this does not need to be a cohesive narrative about your entire project. 
•	You are not obligated to create slides. But of course, feel free to use visuals to convey information, ideas, or problems.
•	Think of this as time to tap into and/or grow the collective intelligence of the entire group. 

Expectations for the Spotlight Meetings: 
This is a time for the larger team to get connected with the immediate team and share any interesting insights/difficulties anticipates/challenges and it’s an opportunity to get feedback from everyone else. It is not a dry status report. 
* Take 15/20 minutes to give an overview of the project as the four fellows conceive of it; what approaches we are envisioning; talk about the data as you understand it and where it come from
* Once we gave the background, tell a little story of what you’ve learned. You did a little bit of preliminary data exploration – what did we encounter? (duplicates) what are some patterns? Make a couple of visuals that tell the story. Pick a story that is either interesting to the audience or you want feedback from? We are iteratively building up the pieces and the Spotlights offer an opportunity to refine things. 
* Structure who is presenting? Best practice is to have everyone talk a little. There are three spotlights that we are all going to do, so we could each just do a spotlight each. 
* Run-through on Monday afternoon with Data Scientists
* There should be an assigned note-taker who takes down questions and feedback.


Setting up GIT 
 Create a folder for Data Exploration  folder for each person  each person can push they exploratory code 
 anytime you create a new folder, have a ReadMe markdown for it to give a description 


# June 23, 2020

Topic Models

Ben, the lead open source investigator, he sources the narratives (sub) emerging that are disinformation and then he labels a 100 positive examples (are disinformation) and a hundred negative cases 

In the articles, Maggie is retraining the model  

Narratives 

Task to be done either individually or by person, identify 4-5 subnarraives, use 4-5 keywords 
How many articles talk about colloidal silver? 
*  r/conspiracy theories is a good place to start 
*  coverage of conspiracy theories would be good 
*  buzzfeed (has disinformation reports)
*  Atlantic
*  NYT

Process:
1. Work your way through a reading list 
2. Keep a running informal place to keep track of references and summary of readings
3. Have a running annotated bib 
4. And keep questions in this
5. Find the link to the paper 
6. Google doc 
7. Divide and conquer 

**Maggie**
a.	Ask her whether she could add the publication date to the dataset 

Hope
What about a list of twitter handles? 
 if we have a list of fact-checked domains we could try and get that list (some already exist).
 our models will spit out a bunch of classifications. How do we classify those? We could use lists of existing lists of bad domains to cross-reference. We could reach out to these orgs and ask for a list of domains? It’s good to look for publicly available dataset. 
 Pointer Institute – fact-checking collective. They have released stuff in the past
 Southern poverty law center. These do hate group monitoring, so it’s still a bit hateful. 

There are two approaches to sentiment analysis to understand whether the content has positive/negative approach. 
 sentiment analysis hasn’t been used much. 
 GDI did look at an NLP metric dealing with emotions 
 it might be interesting to use both for the positive/negative corpora 
 valence (positive/negative), arousal (intensity of emotion). Disinformation might have higher intensity words, but is something fascinating to look at and possibly incorporate into our model. 
 ANEW 
 Valentina does sentiment analysis and worked with the previous team last year (might be interesting to watch the presentation)

**Richa**
Does anyone verify Ben’s opinion in labeling 100 articles as positive/negative. In an ideal world we would go much higher than that. It’s a limitation, but it’s a start. 

Start with 100  find false positives  tweak model  repeat

•	The dataset we are working with is static, the upside of that is that it gives us better footing for working with the data, the downside is that it’s not a living dataset that is continuously evolving with the sub narratives 
•	We will build a model that can handle new data and new narratives 
Noah:
	Will there be a new dataset at the end of the project to be tested? Very probable. 

**Maya**
	Can we get data on when the domain was set up? 
 We can add the date when GDI platform “ingested” the domain
This could be public record, when the domain was established? We could potentially get an API to collect all of those dates. 

Data comes from Veracity 

**Maggie** 
•	The publication date can be obtained (either tomorrow or Thursday) 
o	GDI tries to crawl with good frequency for some of the sites that field a lot of material, so those are crawled daily; less commonly crawled sites might not have an accurate published date (and the date assigned is that of a crawler) 
o	Domain metadata model does exist, but separately from the article collection/model 
•	What is the threshold for assigning domain level classifications?
o	We should not necessarily recreate the existing model 
o	The dataset was not generated by any kind of classifier. Some of them are manual, some are with high degree of disinformation sub-narratives. 
o	Domains are not currently scored and therefore there is no threshold. The sites that are manually/automatically flagged make the domain bad. 
o	We should try to solve this problem as independent of the domain as much as possible. 
o	For the future, GDI would like to eventually aggregate metadata signals and article scoring together, but we are doing this ground-up from the content up. 
•	How do you train the model from Ben’s 100 articles? 
o	There is a list of quality sites that are assembled (NYt, etc.). Every topic begins with finding examples of disinformation of this topic. For this topic, to generate more positive examples, Ben tracks various narratives (on 4chen, etc.) that are picking up traction. Then he will get a term that everyone is using (like population control) and then GDI look for articles that have that sub-narrative (a dozen weekly) (narrative is Covid). Maggie doesn’t remember the precise threshold as to how many hits/time of subnarrative , but websites with consisten number of hits with subnarrative were labeled as disinformation, and all articles from this list make it into the positive list. They also use a keyword detector to see how many total articles the site posted on the topic, then they pick the top 150 hits from specific sub-narratives. They know what stories are coming out from them and then flag. 
•	Is there documentation for this? 
o	Maggie has documentation for something else but similar, but she will try to find it. 
•	What is the timeline for collecting these narratives? 
o	Depending on the website, the crawling will be daily and in general sites with more frequent content get crawled more. Crawling ranges from daily to once every two weeks. 
o	For the dataset construction process, Ben changes those weekly almost. The keyword hits (coronavirus, corona, covid-19, covid, Wuhan-virus, China-virus) and this hasn’t changed much over the course, although a few new ones were added. This is the first layer that stays fairly static. This is the NARRATIVE. 
o	The sub-narrative changes every week. 
•	Is there a record of sub-narrative? 
o	Important to note that not all articles will contain sub-narratives 
o	5-G narrative showed up several weeks in a row 
o	Maggie can export a list of all of those and get that list to us 
o	We don’t want to be wedded to sub-narrative because they always change 
o	The training set encompasses all of the sub-narratives. You could train a specific model to look for any of the given smaller narratives. What GDI is hoping to do is generalize a bit more with the types of words used, phrases, which would help us move away from what we think is disinformation to the more abstract level. There are inherent problems in constructing dataset this way because there are articles that don’t contain sub-narratives but that are disinformation (our data has that since we scrape all articles from a bad domain). If we are thinking about a very basic type of model where we count words, that would be too simple. Looking at other features would give possibly more insight. 
o	In GDI there are two detectors: classifiers, and key-word detectors that send to classifier. This is the top-level narrative. Sub-narrative keyword is a different thing. 

Any other suggestions on what to do? 

Look for any differences between the two sets of data? 
Are some longer and some shorter? 

**Vaughn**
 Structure some of your work for the spotlight? What did we learn? What is the scope? Initial data analysis. Describe what it is and what you’ve learned about it. Summary statistics? A bit of visualizations?
 Charter 

Send Lucas emails 



# June 18, 2020 

What is the distribution of words in each dataset? 

ZIPF distribution – frequency of word use in most languages. It has an extremely long tail. 

You can weigh words through their distribution position. Information Entropy. 

The goal of the readings (research paper readings) is to start a discussion about each one and to capture the discussion about what we think we learned and how it will guide our work 

Action Items: 
**Vaughn** – will look for an NLP tutorial from last year
Start on the readings list:
1.	One of the fellows should go an find a good survey article on NLP techniques 
2.	Data Campus has basic NLP tutorials
3.	Look at a few tutorials and narrow them down, have others test them, and yet others pick one
4.	Start thinking about what tools we want to use to track tasks 
5.	Download Trello to test it out 

**Vaughn** will set up a Wiki and we can put potential NLP resources on there 

Two ways in which article becomes part of the dataset:
1.	Human labeling

Import langdetect 

Semantic embeddings 

