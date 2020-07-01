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

* Managing bias in algorithms that regulate online content: https://link.springer.com/chapter/10.1007/978-3-319-67256-4_32

Richa: This paper talks about how our bias can seep into the algorithm which classifies disinformation. They used data of 100,000 wikipedia comments which have been manually labeled as per their toxicity levels. The researchers wanted to see if the gender of the labeller makes any difference in the label that a comment receives. They found that women on average found the same comment less toxic, also men had more similar scores given to comments than women. The scores given by women were more spread out.

* Brief history of dominant frameworks for thinking about regulating online content: https://misinforeview.hks.harvard.edu/article/content-governance-in-an-age-of-disinformation/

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