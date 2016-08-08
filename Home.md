##Animal Wildlife Estimator using Social Media

Welcome to the AnimalWildlifeEstimator wiki!   
For any questions reach out to _Sreejith Menon(smenon8@uic.edu)_

### Need for a wildlife population estimator using Social Media images: 
Manual estimation of animals in wild is troublesome and is known to be prone to errors. The guidelines for deciding if a particular species is __endangered__ or __critically endangered__ within a geographic region is often very stringent. [(Reference: Categories and Criteria.)](http://www.iucnredlist.org/static/categories_criteria_3_1)    
Thus, there is an urgent need for accurate predictions of population of species in different geographical regions. 

### IBEIS: 
IBEIS (Image Based Ecological Information Systems) is a project that gives us the capability of uniquely identifying individuals (currently limited to animals with stripes/wrinkles/any distinguishing unique pattern) from photographs. IBEIS API's have the capability of extracting different ecological features as well as biological features from the photograph. For more information on IBEIS refer [IBEIS home](http://ibeis.org/wordpress/). The IBEIS API's forms the basis of all feature extractions for images in this project.    

### End Goal:
An intelligent and near accurate population prediction model from Social media photographs is the end goal of this research project. A fully implemented model will scrape public albums of safaris that are shared in various social media platforms. These scraped images will then be fed to IBEIS image recognition system and then feature extraction can be done using IBEIS APIs. Using the extracted features and the learnt population estimation model, population of a certain species limited to a certain geographic region can be then estimated.    

### Bias Considerations:
The population estimation model should take into consideration the bias of human photographers while performing population estimation. Without considering the bias, the population estimation could be widely off the actual numbers.    
Bias is introduced from the moment a tourist decides to click a photograph of a certain animal. The question to be addressed here is that, __is there an inherent bias in humans towards certain species of animals than others. This could lead to a certain species being photographed more than the other__. For instance, in a setting where there are many zebras and few giraffes, is it likely that the few giraffes will be photographed more than the zebras? Mathematically, will the average number of photographs per giraffe be very large compared to average number of photographs per zebra. If this is indeed true, then it means giraffes are more likely to be photographed than zebras. This will result in better coverage of giraffe individuals than zebras and in a model with no bias consideration, the estimated zebra population will be widely *under-estimated* while the giraffe population could be *over-estimated*.

