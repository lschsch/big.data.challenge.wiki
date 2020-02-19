Welcome to the big.data.challenge wiki!
Here is the description of our assignment. 

Mental Health Correlation
Lindsay, Kirill, Laura


https://github.com/lschsch/big.data.challenge

Context:
Prevalence-by-mental-and-substance-use-disorder is an excel document available from https://ourworldindata.org/mental-health#depression by Hannah Ritchie and Max Roser (2018), and contains mental health frequencies for 231 regions around the world over a 28-year period. This data, containing frequencies for depression, anxiety, bipolar disorder, schizophrenia, eating disorders, and alcohol abuse, comprises over 60,000 data points.
Trends within the frequencies of mental illness diagnostics are common, as there is believed to be considerable correlation between certain mental disorders (Mendels 1972). Underlying causations such as living conditions, genetics, and chorionic physical conditions may result in an increased likelihood for certain mental disorders to be present. The amount of correlation present between disorders varies depending on the disorders as well as external factors creating greater risk of illness. Recent research shows increasing rates of anxiety and depression diagnosis as a result of increased social media and video gaming usage with technological advancement in recent years (Hudson et al. 2010). 
The global mental health data display providing our data does not consider these correlations when calculating the global percentage affected by these disorders. In this analysis, our aim is not to recalculate the global percentage affected by these disorders considering correlation, but rather analyse how these disorders are correlated, and whether that correlation has changed over a 28-year period. As a result of intense variance within health care and resource abundance between countries, we will not be analysing correlation between countries, rather noting variance in correlation over the years.
We aim to first determine the correlation between the mental disorders for each of the 28 years this study was conducted, and secondly, observe trends and relationships within this correlation. Specific causations may result in trends in the slope of the correlation as socioeconomic factors evolve. Disorders stemming from genetic origin should have a slope of zero when plotted against other genetic disorders as technological advancement should have no effect on the frequency of genetic conditions. That being said, when plotting genetic disorders against disorders stemming from societal influence, we expect an increasing linear relationship as technological advancements show a positive relationship with certain mental illness frequencies (Hudson et al. 2010). 

Workflow:
1.	After having found the website from which we got our data (mentioned above), some initial inspection led us to cleaning. The data contained various types of Entities for which data was listed. This included countries, regions, and even some data for the entire world. For the purpose of our analyses, we only wanted to include the data for countries. Going through the list of Entities included in the data, we made a list of all the regions we did not want to include, and then removed the corresponding entries in the data frame, to get the set of data we wanted to work with. 

2.	The next step in this was the actual analysis. With some serious farmer coding, we were able to create individual correlation tables for each of the 28 years. These were saved and stored. Later, with some assistance, we created a loop function which replaced the farmer coding and automatically produced the 28 correlation tables 

3.	Next, we formatted the tables by assigning names for each Colum and row. The “upper” function was used to remove repeat correlation values. Tables were then given unique names corresponding to the year of data that it stores.

Results:
Correlation varied dependent on the mental illnesses concerned. Bipolar disorder showed greatest correlation with eating disorders, with a correlation coefficient ranging between 0.72 and 0.73 over the 28-year period (figure 1). Anxiety and drug use, anxiety and eating disorders, anxiety and bipolar disorder and eating disorders and schizophrenia also showed strong positive correlation. From 1990 to 1997, alcohol and drug abuse showed the most negative correlation with a range of –0.13 to -0.17, but in recent years, anxiety and alcohol abuse has developed a stronger negative relationship with a range of -0.15 to -0.17. The weakest relationship was between alcohol abuse and eating disorders with a correlation coefficient ranging from 0.02 to 0.05.
Drug use disorders and Schizophrenia showed the greatest variance throughout the 28 years with values ranging from 0.39 to 0.50 (figure 1). Eating disorders and schizophrenia, eating disorders and bipolar disorder and anxiety and eating disorders showed the least change over time with a variance of only 0.01.
 		Bipolar disorder 	Eating disorders	Anxiety disorders 	Drug use disorders 	Depression
	Schizophrenia 					
 	 	 	 	 	 	 
Schizophrenia 	 	 	 	 	 	 
Bipolar disorder 	0.22 to 0.26	 		 	 	 
Eating disorders	0.69 to 0.68	0.72 to 0.73 	 	 	 	 
Anxiety disorders 	0.45 to 0.50	0.67 to 0.68	0.69 to 0.70	 	 	 
Drug use disorders	0.39 to 0.50	0.35 to 0.40	0.41 to 0.51	0.58 to 0.63	 	 
Depression	0.12 to 0.19	0.13 to 0.17	0.23 to 0.27	0.36 to 0.38	0.34 to 0.36	 
Alcohol use disorders	-0.02 to -0.06	0.04 to 0.07	0.02 to 0.05	-0.14 to -0.17	-0.13 to - 0.17	-0.02 to 0.08

	Figure 1: Table of correlation coefficient range with various mental health disorders

Citations: 
Hudson, Christopher G. “Socioeconomic Status and Mental Illness: Tests of the Social Causation and Selection Hypotheses.” Wiley Online Library, John Wiley & Sons, Ltd, 24 Mar. 2010, onlinelibrary.wiley.com/doi/abs/10.1037/0002-9432.75.1.3.
Mendels J, Weinstein N, Cochrane C. The Relationship Between Depression and Anxiety. Arch Gen Psychiatry. 1972;27(5):649–653. doi:10.1001/archpsyc.1972.01750290063012
Ritchie, Hannah, and Max Roser. “Mental Health.” Our World in Data, 20 Jan. 2018, ourworldindata.org/mental-health?fbclid=IwAR35440n8ureF2IJaeW1DZp70uuRStzXXthV2mCE7mMV4fw8EEsCYpL6OLQ#depression.

