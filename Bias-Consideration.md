## Self Reporting Bias for photographs of animals

The population estimation model should take into consideration the bias of human photographers while performing population estimation. Without considering the bias, the population estimation could be widely off the actual numbers.   

### Self Reporting Bias while photographing animals
#### Level 1 Bias
Bias is introduced from the moment a tourist decides to click a photograph of a certain animal. The question to be addressed here is that, __is there an inherent bias in humans towards certain species of animals than others. This could lead to a certain species being photographed more than the other__.    
For instance, in a setting where there are many zebras and few giraffes, is it likely that the few giraffes will be photographed more than the zebras? Mathematically, will the average number of photographs per giraffe be very large compared to average number of photographs per zebra. If this is indeed true, then it means giraffes are more likely to be photographed than zebras. This will result in better coverage of giraffe individuals than zebras and in a model with no bias consideration, the estimated zebra population will be widely *under-estimated* while the giraffe population could be *over-estimated*.    

#### Level 2 Bias
The next level of bias is introduced when the tourist decides to share the photo he/she clicked on a social media platform. The factors that influenced the likelihood of an individual animal being photographed __may or may not be__ same in determining whether an image of an individual __will or will not__ be shared on a social media platform. __Determining social media biases will be a major part of the project.__     

#### Importance of Bias calculations
Both level 1 and level 2 bias will play an extremely important role in estimating the species population using social media photos. Quantifying the social media bias for each species will help in determining how many photos of a particular species has to be posted online within a limited pre-decided time interval such that the population estimation model can give an acceptable prediction. This in turn will help us to determine the minimum number of people that has to go on a safari (under the assumption that every person who went on a safari at least clicked some minimum number of pictures).


Apart from the bias towards species, bias due to other ecological or biological factor that influences the likelihood of an individual being photographed is also addressed in this project.    
For instance, are babies more likely to be photographed than adults. Or are animals that look to the left more likely to be photographed than the animals that look right.    

Below are the all kinds of bias analyses done in the scope of the project:
* By species
* By age of the animal
* By sex of the animal
* By quality of the animal in a given image 
* By view point of the animal (also known as yaw)
* By exemplar flag
* By position in the amazon mechanical turk album (also known as *Position Bias*)
* By geo-spatial location of the image (also known as *Location Bias*)