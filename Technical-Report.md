# Effects of Deforestation Worldwide

**Code Name:** Deforest-MCG

**Team Members:** Molly R. Kappes, Jun Song, Zachary F. Shanshory, Drishti Vidyarthi

**Affiliation:** <br>
Info-201: Technical Foundations of Informatics <br>
The Information School <br>
University of Washington <br>
Autumn 2019 <br>

### 1.0 Introduction <br>
**1.1 Problem Situation** <br> 
_Stakeholders:_ Organisms that are native to the forests (plants and animals), indigenous people that live nearby, loggers, miners, farmers/cattle ranchers, and the government (Bradford, 2018). <br>
_Setting:_ Forests across 189 different countries (Bradford, 2018). <br>
_Policy and Ethics:_ Deforestation is leading to other environmental issues such as climate change by increasing the amount of carbon dioxide in the atmosphere. Also, as more animals are forced out of their habitats, it is creating a larger risk for species extinction. There have been policies issued by the UN to address this issue, such as the Paris Agreement created to address climate change by focusing on greenhouse gas emissions (Heller, N., Stolle F., 2016). <br>

**Envisioning Card Use**: 
Card 1: The Long Cycles in Nature card explains that, “relative to human lifespan, some natural processes occur quickly. Other natural processes take hundreds or thousands of years. For the latter, interacting with the nonhuman world requires us to think of systems that will extend far beyond a single human lifespan.” This card delves into topics regarding some of the social and ethical concerns within our problem. Firstly, deforestation can cause dramatic changes to our climate and surrounding environments by removing carbon storage pools that would otherwise be controlling those carbon dioxide levels. This proves to be harmful to humans and the rest of society, as we already emit ridiculously high levels of carbon dioxide. If the rate of emissions aren’t slowed down, deforestation has the potential to harm the current generation, as well as the following generations of humans that come after us. In regards to ethics, deforestation is highly destructive to plant/animal habitats everywhere on earth. Since these organisms don’t get to have a say in the destruction of their homes, we need to consider their safety when carrying out these actions. 

**1.2 What is the Problem?** <br>
The problem our group is focusing on concerns deforestation throughout the world and the rate at which it has occurred over the past several decades. As deforestation destroys the lives of organisms and their surrounding ecosystems, it also makes the world more dangerous for humans. With forests and rainforests being logged/removed at alarming rates, it’s important for humans to understand the ecological and societal repercussions of their actions (Schwartz, 2014).

**1.3 Why Does it Matter?** <br>
Our planet thrives because of ecological factors such as biodiversity, and since such a large scale of wildlife lives within forest biomes, we need to make sure that their lives are being considered. We cannot continue to allow money and other economic factors cloud the fact that the world’s forests are a necessary part of our planet’s wellbeing, and they need protection (Schwartz, 2014). 

**1.4 How Will it be Addressed?** <br>
We will address this problem by understanding how the rates of deforestation have been changing overtime and in which places deforestation has had the largest negative effects. We will create some interactive visualizations to show the importance of this data, and so that those viewing the project can easily understand the problem. Additionally, we will be using large data sets that have information on 189 of the world’s countries to reveal any trends based on region.

### 2.0 Research Questions <br>
**RQ #1:** What effect does logging and anthropogenic causes have on forests worldwide annually? <br>
**RQ #2:** How have deforestation rates changed overtime and how effective are current measures taken to reduce deforestation? 

### 3.0 Possible Data Sets <br>
Both of our datasets were created by developers and employees working at the Gapminder Foundation in Stockholm, Sweden (“About Gapminder”). <br> <br>
Dataset 1: The first dataset was constructed to describe how much land area across the globe is covered with forests from 1990-2015. The dataset was accessed through the Gapminder website (https://www.gapminder.org/data/). Gapminder retrieved the data from the Food and Agriculture Organization (FAO). Each observation in the first dataset lists a particular country, and each variable lists the specific year to be looked at. In terms of size, the dataset contains 189 different countries across 25 years. Some of the data points are not included in the Gapminder datasets, and will not be considered (as “NAs”) when performing data wrangling and making visualizations. <br> <br>
Dataset 2: The second dataset was created to demonstrate the amount of wood removed (in cubic meters) for production of goods and services other than energy/fuel from 1990-2011. Similar to the first dataset, it spans across 189 different countries across 21 years. This data set was also accessed via the Gapminder website, which had processed the data from the FAO like in dataset 1. Each observation lists the country and each variable lists the specific year. Some of the data points are not included in the Gapminder datasets, and will not be considered (as “NAs”) when performing data wrangling and making visualizations. In addition, we had to use the gather function from the tidyr package to rearrange the data to make the scatter plot easier to make.<br> <br>

**Envisioning Card Use**: <br>
Card 2: The Crossing National Boundaries card states that, “nations have different rules, customs, and infrastructure that affect the use of a technology.” This can pose as a weakness within our dataset, as we don’t know what each country’s laws or customs allow/prohibit when it comes to deforestation and logging. In other words, Australia may have more strict deforestation laws than we do here in the U.S. It would have been useful if Gapminder included information on what limits these different countries or regions have when it comes to cutting down trees and forests. This information could have alluded to reasons why certain countries had lower forest coverage or higher wood removal rates than others. <br>
Card 3:
Data Wrangling: We organized the data by creating an Excel spreadsheet and formatted the data from Gapminder to fit within each cell. Blank values from the datasets were not included when doing data wrangling/analysis. Then, we were able to convert the spreadsheet into a comma-separated values (csv) file which could be used in Rstudio. 

### 4.0 Info Visualizations <br>
![Forest Area Coverage](https://en.actualitix.com/doc/maps/wld/world-map-forest-area-by-country.jpg)
**_Figure 1_**: This map shows the percentage of forest coerage around the globe. Our group intends to replicate a similar interactive visualization for our project. (Source: _The World Bank_)

![Deforestation Visualization](https://www.maplecroft.com/siteassets/images/risk-indices--product-images/cms_global_dfr_q2_v03.png)
**_Figure 2_**: This map shows areas with risks of deforestation. The intensity of the risk is indicated by the color shown on the Deforestation Index Scale. Our group plans to create a similar visualization with our wood removal data set. (Source: _Verisk Maplescroft_)

### 5.0 Team Coordination <br>
* Weekly Meetings: We will meet on Fridays from 4:30-6:00 every week and will schedule more meetings if necessary later during the quarter. <br>
* Individual Goals <br>
   * Molly R. Kappes: To gain skills in data analysis using R and apply them to effectively gain insight on real world problems. <br>
   * Jun Song: To apply my knowledge of R to better communicate data sets to others. <br>
   * Zachary F. Shansory: To improve my skills for parsing through datasets and obtaining values such as means, standard deviations, and more. Learning how to process data into impressive visualizations. <br>
   * Drishti Vidyarthi: To learn how to analyze and understand data better using R. I also want to understand how studying these large sets of data can help us find solutions to larger scale problems. <br>
* Communication Platform: We will be using a group text message chat to update each other on project changes, meetings, and anything else concerning the project. Our group will be meeting at least once a week to work on the project. <br>
* Feedback/Communication Standards: We will do our best to divide the work and complete our assigned tasks in a timely manner. We will then look over each other’s work to make sure everything matches in our project and is running smoothly. We will provide one another with constructive criticism and help each other when needed. At our meetings we will delegate tasks, brainstorm ideas, and make plans for the following week.

### 6.0 Questions for Teaching Team 
No questions at the moment.

### 7.0 References <br>
1. Figure 1 - The World Bank. “Forest Area (% of Land Area).” Actualitix World Data and Statistics, https://en.actualitix.com/country/wld/forest-area-by-country.php. <br>
2. Figure 2 - Verisk Maplecroft. "Deforestation Index 2019." https://www.maplecroft.com/risk-indices/deforestation-index/
3. “Deforestation: Facts, Causes &amp; Effects.” LiveScience, Purch, 4 Apr. 2018, www.livescience.com/27692-deforestation.html.
4. Harris, Nancy, and Fred Stolle. “Forests Are in the Paris Agreement! Now What?” World Resources Institute, 26 Sept. 2018, www.wri.org/blog/2016/01/forests-are-paris-agreement-now-what.
5. Schwartz, Jason. “6 Reasons Stopping Deforestation (Still) Matters.” Greenpeace USA, 16 Nov. 2015, www.greenpeace.org/usa/6-reasons-stopping-deforestation-still-matters/.
6. “Data.” Gapminder, www.gapminder.org/data/.