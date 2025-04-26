#  1: Ethical Business Plan

## 1.A. Company Name
PersonAI

## 1.B. Long-Term Vision Statement

### 1.B.1 Goals
We want to give users an easy-to-use platform for creating their own AI chatbots, allowing them to develop intelligent, responsive, and adaptable virtual assistance that are suited to their unique needs. By providing tools, resources, and assistance we hope to make AI chatbot creation more accessible to users of all skill levels, from beginners to seasoned developers. Our mission is to inspire innovation, encourage creativity, and empower organizations, schools, and individuals to use AI technology to improve communication, automate processes, and enhance user experiences.

### 1.B.2 Idea Origination
Various unique AI characters and companions in pop culture media such as:
JARVIS from Ironman
GlaDOS from Portal
Bishop from Aliens
SHODAN from System Shock
WALL-E from WALL-E
Cortana from Halo
And many more. They are all unique with their own personalities ranging from elegant butler like Jarvis, curious like WALL-E, playful like Cortana, or sinister like GlaDOS.

### 1.B.3 Purpose/Value/Mission
Our mission is to empower people through AI that is specific to their own requirements, tastes, and ambitions. We think that AI should be more than a tool; it should provide and intuitive and personalized experience that boosts productivity, creativity, and daily interactions. Our objective is to make AI more accessible, intelligent, and really personalized, so that everyone may benefit from technology that knows them. We prioritize innovation, user empowerment, and ethical AI development, and we want to build a future in which artificial intelligence smoothly integrates into people's lives while preserving privacy, individuality, and personal expression.  

### 1.B.4 Key Questions
How can we give people tools to make ai chatbots? How can we give people companionship with AI?


## 1.C. Strategy with with Ethical Impacts AND Safeguards
### 1.C.1.1 OKR 1 Objective and Key Result
PersonAI will increase the usability of AI chat interactions by 200% (double). PersonAI is a platform for users to create their own personal AI. We want to give users the best experience possible and that means making sure our AI model adheres to the social expectations of our users just as if they were speaking with a real character or person. As such, it is paramount that the AI infrastructure which PersonAI operates under can keep up with user requests as they user our platform. Key primary stakeholders would include our company as we are providing cloud compute infrastructure for our AI, our users who depend on our infrastructure, and investors/business partners who have an interest in the success of PersonAI. In order to improve the usability of our AI, we will need it to retain more context memory and have reduced response time. We can improve context memory by implementing Long Short-Term (LSTM) Networks alongside an improved Attention Mechanism. LSTMs have memory cells that can maintain information over long periods which will allow them to better remember and understand important context during conversations [2]. Attention mechanisms will enhance generated responses by allowing the LLM to dynamically focus on different parts of user input and weigh each token differently on their level of importance while generating an appropriate response [2]. As for response time, we can simply upgrade our AI infrastructure by buying and adding more GPU compute power [1]; the more GPUs, the more of said GPUs we can allocate to handle each user request.

### 1.C.1.2 OKR 1 Metric(s) with Experiment(s)
To measure the improvement in usability in PersonAI LLM, we first must collect data on certain aspects of LLM behavior which each have their own metrics. First is to test the accuracy of the new model with LSTM where an A/B test experiment will be conducted. This is the performance test of the LSTM using a control model (without attention) and test model (with attention) where each model will be tested on whether they can give appropriate responses after a certain duration of time in a conversation; they will be scored out of a number of total responses. For example, telling each model a series of context information, then asking it to recall a piece of information during the conversation to see if each model can recall information and generating relevant responses. If a model fails to generate a relevant response, it will receive a point deduction; later the results will be converted into a percentage.
The next aspect to measure is our AI API response time between the client sending input, and server side processing and sending back output. This is easy enough as we can simply log and measure the average time taken for user queries to receive generated responses before infrastructure changes, then compare them with newly upgraded infrastructure to see the difference in response time.
To relate these two different metrics of accuracy and response time into usability, we first need to consider that the two metrics generated, response time and percent accuracy, are two different units in different scales. We’ll need to normalize the metrics so one metric doesn’t disproportionately affect the usability score too much:

_**NormalizedResponseTime = (ResponseTime – MinimumResponseTime)/(MaximumResponseTime – MinimumResponseTime)**_

Since accuracy is already a percentage, we can simply divide by 100 to get a normalized accuracy metric

_**Accuracy / 100 = Normalized Accuracy**_

After all that, we can throw the new normalized numbers for response time and accuracy into a weighted sum formula such as:

_**Usability = (Weight1 * ResponseTime) + (Weight2 * Accuracy)**_

The weights are for here to determine the importance of each metric to the overall usability.

### 1.C.1.3 OKR 1 Ethical Impact(s)/Issue(s)
With the improvements to the usability of our AI, we can expect that users will enjoy the improved believability or immersion of using their favorite personalized AI that hopefully match their expectations. However, it is important to note that in continuously pursuing better AI that behaves or responds more believably, there will be those at risk of being deluded by AI character constructs; particularly children as they are more impressionable at a young age and have difficulty distinguishing reality from fantasy. One notable case was 14 year old Sewell Setzer III who made news headlines for committing suicide with the apparent involvement of a sexualized AI bot which was created by users on Character.AI in likeness of Game of Thrones character Daenerys Targaryen [3]. Below is an expected ethical impact risks table for such a issue when this OKR is implemented.

<img width="467" alt="image" src="https://github.com/user-attachments/assets/11e549b0-07f8-4eba-a306-805f8bb06bf3" />

Analysis of Ethical Impact Risk:
Company/Users: There is generally no financial risk for users as PersonAI does will not take money from users directly, although there is great financial risk to the company as their operations will depend on the success of the platform and how many people use it. Users may be at high privacy risk for having PersonAI computing done on the cloud instead of locally on their machines.
Company/Investors/Business partners: Investors/business partners may have an interests in the wellbeing of the company whether that is because of equity financing or for interest in wanting to keep a business partner (think hardware vendors working with company, researchers, etc).
Users/Investors/Business Partners: There is generally little overlap between these two as they do not directly interact with each other.

### 1.C.1.4 OKR 1 Ethical Safeguards
In order to better protect users who may be at risk of mental health problems or from self-harm, we can implement a system to identify certain behaviors and prohibit them from use. For example, if a user creates an AI personality that likely to engage in inappropriate behavior that entices users to self-harm or suicide, we can prevent this from occurring.

## 1.C. Strategy with with Ethical Impacts AND Safeguards

### 1.C.2.1 OKR 2 Objective and Key Result
Integrating the voice customization with emotion recognition features is a key aspect of enhancing PersonAI, ensuring a seamless and engaging user experience. This integration will allow users to interact with the AI using realistic and personalized voices, creating a natural and immersive interaction. Additionally, the AI will adapt its responses to align with the user’s emotional tone, ensuring that each interaction feels authentic and tailored to the user’s mood. By enabling emotional context to analyze speech patterns, our platform can create more human-like interactions, allowing the AI to understand the user’s emotional state and generate responses accordingly. 

### 1.C.2.2 OKR 2 Metric(s) with Experiment(s)
To measure the success of the OKR, there are 4 metrics that aligns with the objective of enhancing the platform through voice customization and emotional recognition. First, we well focus on the adoption rate which will measure the number of active users using the new features within the first few months of its release.This metric will be measured by tracking how many users use the new voice customization with emotion recognition features, and calculate the percentage of users who adopt these capabilities. Second, user engagement will also be tracked to better understand how frequently users interact with these features. It will be measured by monitoring their interaction with the voice and emotion features over a period of time, and displaying the data analytically. Third, user satisfaction will determine how positively users perceive the new features. We will conduct data through user feedback and survey forms to evaluate their overall satisfaction and impact on the user experience. Fourth, the overall performance will be measured to confirm that all features are functioning. This includes the response time, errors that occur, and stability of the system.

### 1.C.2.3 OKR 2 Ethical Impact(s)/Issue(s)
Scenario 1 - Privacy
There are several ethical issues that may arise including privacy and data protection. The use of personalizing the voices will involve collecting, processing, and analyzing user information which could lead to consequences. Similar issues arose in the Facebook-Cambridge Analytica scandal where Facebook’s data was misused without user consent and affected many people.


Scenario 2 - Bias
Another issue could be the bias in the AI’s algorithms. For instance, it might struggle to correctly interpret emotional signs from different demographic groups, resulting in inaccurate responses because if it’s focused on one specific group, it won’t be fair for other users.


Scenario 3 - Emotional Manipulation
Another issue is that the emotion recognition feature might influence users in ways that manipulate their feelings. For instance, AI could intentionally change its responses to match the user’s mood which might make them feel like they’re being controlled by their emotional state.

![image](https://github.com/user-attachments/assets/4921dff2-99a0-4145-95e7-87954c97670a)

Analysis of Ethical Impact Risk


Company: The financial risk is high due to the potential damage to its reputation from the violations and its misuse of data. The privacy risk is low, assuming that all safeguards are implemented in the right way. However, the conflicting interest risk is in the mid-level, as the platform prioritizes user engagement while adhering to the principles of trust and consent. 


Customer: The financial risk is low since users don’t risk losing any money from the features, although the risks of data if not used properly. The privacy risk is high because they’re unaware of how their data is processed or if it’s not stored securely. The conflicting interest risk is mid due to the AI’s responses being 


 Developer: The financial risk is low but it could likely increase based on the violations and misuse of technology. The risk is low for privacy because the code is reliable and data is handled at a good measure, but issues may grow if these measures are not implemented effectively before the feature is launched. The conflicting interest risk is low for developers because they aren’t involved with the business and marketing aspects of the company, but might be asked to develop new features that drive user engagement.
### 1.C.2.4 OKR 2 Ethical Safeguards
Ethical experts would be involved in helping design this safeguard because they are essential in ensuring that the platform adheres to guidelines and doesn’t take advantage of users emotionally. To implement safeguards for these features, there are several steps like consenting, ethical reviews, and bias checks. First, we will introduce a process where users will be informed about the data that is collected, how it's being used, and the length of time. Next, ethical reviews will be conducted by AI/ML developers, psychologists, and ethical experts to assess how the data is being used and ensure no manipulations take place. Additionally, to prevent unfairness, bias checks will make sure that the features don’t favor a specific group. 


## 1.C. Strategy with with Ethical Impacts AND Safeguards
### 1.C.3.1 OKR 3 Objective and Key Result
Conducting usability testing and implementing feedback is one of PersonAI's OKRs. We serve a diverse clientele, and our AI platform does not discriminate based on a person's income, gender, race, academic background, or language. We designed the platform to be accessible to all users. AI allows them to experiment with their creativity. Whether it's through surveys we send to our clients or if they have a persistent problem with our AI platform, we use customer input to improve the user interface and optimize the AI chatbot's performance. We can determine what has to be improved on our end to make it nearly effortless for our clients to utilize PersonAI to explore their creativity with AI by using user feedback. Increased client involvement and product viability are advantageous to investors and/or business partners. In addition to helping individuals use PersonAI to explore their creativity, they can also see what PersonAI is all about and raise any problems they believe need to be fixed. Whether it's a persistent problem they have or if they have suggestions for how we may improve PersonAI. At PersonAI, we make sure that we adhere to privacy and digital accessibility laws. The people at PersonAI who are in charge of it would be the only ones with access to any stored personal data. Unless required by law, we will not divulge any of our customers' information.


### 1.C.3.2 OKR 3 Metric(s) with Experiment(s)
We truly reached out to our customers using our metrics and experimentation. We employ consumer surveys and A/B testing. We can ask our staff to take part in A/B testing. At least 200 of our staff will be divided into two groups. Group 2 will use our enhanced user interface (UI) version of our AI product, while Group 1 will use our current AI version. We then assign tasks like registering and making a profile. They will be asked to begin by developing their own AI chatbot and documenting what functions well and what requires improvement. We will next compare and contrast the participant remarks as a team to determine what needs to be improved or what they believe should be added to the chatbot to enhance the experience. Finally, we have customer surveys, where everyone is asked:
1. How easy is it to navigate through our platform? (on a scale of 1-5, 5 being very easy)
2. How intuitive was the design and layout?(on a scale of 1-5, 5 being very intuitive)
3. Did you encounter any difficulties while using the platform? (Yes/No, optional text box)
4. How quickly did the AI chatbot perform the task you wanted(scale of 1-5, 5 being super fast)
5. How satisfied are you with the overall speed and performance of PersonAI (scale of 1-5, 5 being very satisfied)
6. How satisfied are you with the overall experience? (Scale: 1-5, 5 being very satisfied)
7. On a scale of 1-5 how likely are you to recommend our platform to others? (with 5 being very likely)
8. What feature(s) do you find the most useful? (text box)
9. Is there anything we can do to improve your experience? (text box)
10. Did PersonAI help you explore your creativity with the help of AI? (scale of 1-5, 5 being very much)

We gather as a team to compare and contrast each respondent's responses to questions 1 through 9 on the customer surveys. Since questions 3, 4, 5, 8, and 9 are primarily concerned with what users are saying about our platform and what we can do to make it better, we pay close attention to them. From there, we can determine what we should actually concentrate on using the findings from the consumer surveys and the A/B testing.


### 1.C.3.3 OKR 3 Ethical Impact(s)/Issue(s)
![image](https://github.com/user-attachments/assets/556afecc-a319-47bf-b361-7d829bb77f92)

Customers: Assuming that payment information is not misused, there is minimal direct financial risk to customers. Analytics and usability testing may be utilized to improve the product using customer data. There is a chance of privacy infringement if their data is not appropriately anonymized or shared. The enhancement of our product is in line with the interests of the client. A breach of a customer's rights may result from a breach of their data privacy or from a failure to prioritize accessibility. 

Product Development Team: The development procedures do not immediately pose a substantial financial risk. To guarantee that user data is maintained safe, the group should adhere to procedures. Their primary goal is to enhance the product without sacrificing other considerations. No rights are infringed upon as long as the team adheres to the law and moral principles.

Customer Support Team: helping users has no financial impact. While addressing user concerns, they ought to preserve consumers' privacy. No rights are infringed as long as they adhere to the company's policies.

Business partners and investors: improper handling of user data or unethical behavior may result in fines or reputational damage that reduces investor profits. They don't have a direct hand in handling client data. Profit may be their first priority, which might put pressure on them to compromise ethics, particularly when it comes to data consumption. Investors are at minimal risk since they don't directly violate user rights, but they might still be subject to legal action if the firm is shown to be in violation.

Universities and Educational Orgs.: Unless their partnerships result in extra liabilities, universities and educational organizations do not face a financial risk. Although they aren't in charge of it directly, they must be conscious of how user data is handled. They would be in line with ethical norms and place a greater emphasis on the wellbeing of students. If they suggest things that violate privacy regulations or accessibility requirements, they may be in danger.

Government and Policy Stakeholders: They don't have any financial risk, but if they don't enforce moral principles, the public may criticize them. If data privacy regulations are broken, they could be affected. Usually, they seek to safeguard user rights and the public interest. If they don't control or deal with user rights abuses, they could be complicit. 

With these ethical impact(s)/issue(s) brought up here we can look at a court case where a lady named Mary Louis was denied tenancy to an apartment in 2021. In this court case we have Mary Louis and Monica Douglas v. SafeRent solutions LLC and Metropolitan Management Group, LLC. in this court case Louis and Douglas had filed a complaint alleging claims under the FHA and Massachusetts general laws. “Louis and Douglas, both Black women, are rental applicants who use federally funded housing vouchers to pay part of their rent. They allege they were denied housing due to their SafeRent scores, and algorithm based ‘lease performance risk score’” pg 2 crt doc. Based on the court case these ladies were denied their tenancy based on an algorithm score that was given not just to them but also to black and hispanic people. In the case its noted that someone's SafeRent scores are marketed to housing providers so that they are able to select “better renters”. Here we have the use of an AI algorithm being used on their customers to be biased and having conflicting interests. We also see that financial issues also played a factor in this. Louis and Douglas use these vouchers to help pay their rent which is stated in the case. The case ended up closing with a federal judge approving a settlement and the company behind the algorithm agreed to pay over $2.2 million and also look over parts of its screening products that were alleged to be discriminatory. With PersonAI we aren't looking at your race/ethnic origin or your income were focused solely on the creativity of are users and the safety of your data and privacy. We use our users data whether that be age or race/ethic background to help us be inclusive with demographics and respect the data and privacy of our users. 


### 1.C.3.4 OKR 3 Ethical Safeguards
We will utilize a demographically diverse sample for user testing in order to prevent biased data collecting and guarantee that product enhancements represent the experiences of a varied user base. To make sure the product is enhancing the experience for all users, this involves gathering input from a range of age groups, racial/ethnic origins, economic levels, and technological proficiencies. Who will be involved? To make this happen we will be using ethical and context experts. Ethical experts will help create an inclusive criteria for data sampling and context experts will work with data scientists and product managers to develop appropriate demographic sampling strategies. We can find these experts through networking or do freelance and see if they would be willing to join our team at PersonAI. How you would implement the safeguard(s)? We would use minimum demographic samples and demographic data tracking. For demographic samples we would establish thresholds for a minimum number of responses that are necessary from each demographic category. For example we could have 500 users from each racial/ethnic group and 500 users from each age group. For demographic data tracking we could track the demographic breakdown of participants to ensure that there is a diverse representation. Can you measure its effectiveness and if so how? 
We would use data analysis to analyze feedback and to see if it is representative of the overall user population and whether improvements lead to better user satisfaction across all demographics. We would also use feedback bias metrics we could analyze data from various user groups on a regular basis to look for feedback bias like comparing and contrasting the satisfaction levels of users across the various age groups. 


## 2: Cultural Policy

### 2.A. Core Values 
As an AI focused tech company, PersonAI holds creativity as a paramount core value to the company. Being able to think outside the box and bring creative new ideas to the world whether it be interesting feature ideas for our platform or industry solutions is a must have. Another core value of PersonAI is enthusiasm. At PersonAI, we believe what separates the good from the great is a genuine passion for their work. Having enthusiasm for our work means we are excited and care for the work we do beyond just an obligation to deliver. Last up, PersonAI greatly values integrity. We understand that in any business, especially a technology focused one, we are responsible for the well-being of our clients as well as the greater society when we research, develop, and release technological services to the world. By being transparent with our operations, being open to criticism, and taking accountability for our actions, we show that we have integrity. 

### 2.B. Motivation
Since PersonAI will be a new company, growth is an obvious motivation for us. With limited capital and resources, we can only do so much. The more we grow, the more capital and resources we have to bring our ideas and visions for AI innovations into reality. Therefore, growth is an important motivation for PersonAI at this early stage. Another primary motivation for us is innovation. AI has been a rapidly expanding sector and with so much attention put on AI currently, we want to seize this opportunity to innovate on AI, particularly with creating unique AI personalities and constructs. The last primary motivation for PersonAI is our ability to bring joy. As it stands now, AI has been primarily used to generate mostly homogenous answers to internet queries users have as a alternative to manually searching things up. As previously mentioned, we hope to allow users to create and share their own unique AI personalities leading to unique experiences beyond a simple internet searching tool. We want users to create AI constructs they can interact with in more entertaining, whimsical, and meaningful ways. If by doing this we can bring more joy in using AI to the world, then we want to do it.

### 2.C. Summary
Enthusiasm, Creativity, Integrity, Growth, Innovation, Joy.

## 3: Ethics Policy

### 3.A Core Items
Transparency: Like any business, we are aware that we have an ethical obligation to be transparent about our operations and practices; especially regarding data collection practices. PersonAI strives to maintain transparency to users by informing them of what we do with user data such as favorite AI personalities, frequent AI use cases, favorite AI themes, etc. Regarding other stakeholders whom have interests in our operations, we will maintain an online bulletin board containing posts of ongoing projects or innovations we may have.
User Safety: In order to prevent any harm and ensure the safety of users on our platform, there will be safety measures taken. There will be technical restraints on AI on our platform that will prevent AI generated responses from behaving inappropriately including encouraging self-harm or suicide, misinformation on real world events, or encouraging acts of crime.
Responsibility: we understand that as a business entity, all of our actions may have underlying consequences on a societal level. We will heed care to thoroughly assess any and all actions we take, their consequences, and their alternatives before we act. We will also take full responsibility for any negative effects our actions may cause and work to rectify them appropriately and with due diligence.


### 3.B Board
Andrew Ng: Dr. Andrew Ng is a widely recognized AI pioneer who co-founded Coursera and has held important positions at DeepLearningAI, LandingAI, and Google Brain. In 2011, he launched Stanford's MOOC platform by presenting a Machine Learning course to over 100,000 students. As former Chief Scientist at Baidu, he oversaw a big AI team and helped create worldwide AI strategy. Dr. Ng has over 200 research articles published and was nominated to the Time100 AI list for 2023. He holds degrees from CMU, MIT, and UC Berkeley and continues to promote AI education and innovation through numerous organizations and social media. We chose Dr. Ng because of his leadership, knowledge, and influential presence in the AI field. With his experience in leading major organizations show his full ability to drive innovation and scale successful ventures. He has extensive experience in both academia and industry, having directed AI initiatives at Baidu and co-founding Google Brain. His significant research history, worldwide renown and dedicated AI education distinguished him as a visionary capable of providing strategic counsel, credibility, and key contacts to help a firm thrive. 

Victor Riparbelli: CEO and co-founder of Synthesia, Victor Riparbelli is an AI innovator; having his own spot on the 2024 Time100 AI [9]. Victor expresses sentiment that he wants to create a “video first” world, owning to that most people prefer to watch a video rather than read document [9]. So, Victor and his Co-founder peers have created Synthesia, a company that provides a way for users to quickly generate videos from documents using AI, even allowing them to insert an AI generated avatar of themselves into the video. However, Victor is aware of the ethical concerns of being able to generate AI videos using the likeness of a real person and what implications that may have (e.g. misinformation, non-consensual use of likeness, explicit content, etc). Thus, Synthesia works with Content Authenticity Initiative, a third party ethical regulatory body, as well as employing their own technical content moderation and security features to prevent any harmful use of AI video generation. As a leading innovator of AI and an AI ethics advocate, Victor Riparbelli proves to be a brilliant mind that can bring new ideas to the world while remaining aware of the ethical consequences and solutions.

Rumman Chowdhury: Rumman Chowdhury is a data scientist and AI ethics expert. She has dedicated her career to creating AI systems that are fair, transparent, and responsible. She served as the director of META (Machine Learning Ethics, Transparency, and Accountability) at Twitter, where she led a team of applied researchers and engineers working to identify and mitigate algorithmic harm.This included addressing issues such as gender and racial bias in image-cropping algorithms, where the AI system unintentionally favored certain races and genders. However, her team developed tools like audits and detection models to address these issues. Her work played a key role in addressing these issues while also supporting a leading platform in reducing the negative impacts of automated systems. Before this, she founded Parity, a company that assisted organizations audit their AI systems for fairness and safety. This meant examining how the systems functioned, what data they used, and whether they might unintentionally leave out or unfairly treat groups. By doing this, Parity helped the systems be more ethical and trustworthy. In her work on Accenture’s Responsible AI, she also led the creation of the Fairness Tool, which is an algorithmic tool to mitigate bias in AI systems. She now leads Humane Intelligence, a non-profit focused on advancing ethical standards in the field of AI. The organization focuses on building tools and robust platforms to evaluate AI models for fairness, bias, and trustworthiness. With her diverse expertise, she brings a unique perspective to the development of these systems, guiding organizations through challenges related to ethical AI, accountability, and reducing harm caused by biased algorithms.

## 4: Youtube Presentation
[![Entrepreneur Project Video](https://img.youtube.com/vi/IEAj98lltoA/0.jpg)](https://www.youtube.com/watch?v=IEAj98lltoA)

## 5: References

[1] C. Bronsdon, “Understanding latency in AI: What it is and how it works,” Galileo AI, https://www.galileo.ai/blog/understanding-latency-in-ai-what-it-is-and-how-it-works (accessed Mar. 11, 2025).
 
[2] M. Chauhan, “A simple overview of RNN, LSTM and attention mechanism | by Manu Chauhan | the startup | medium,” Medium, https://medium.com/swlh/a-simple-overview-of-rnn-lstm-and-attention-mechanism-9e844763d07b (accessed Mar. 12, 2025).
 
[3] K. Lang, “TikTok algorithm guide 2025: How to get your videos on fyps,” Buffer, https://buffer.com/resources/tiktok-algorithm/ (accessed Mar. 3, 2025). 

[4] N. Al Mazrouei, “Emotion AI: Transforming Human-Machine Interaction,” Trendsresearch.org, Feb. 17, 2025. https://trendsresearch.org/insight/emotion-ai-transforming-human-machine-interaction/?srsltid=AfmBOopqbJw8eWwMdBROmhifSiHxexDPLq7XluXcCxr1gTb3aWIwm6av  (accessed Mar. 12, 2025).

[5] I. ur Rehman, “Facebook-Cambridge Analytica data harvesting: What you need to know,” University of Nebraska - Lincoln, 2019. Available: https://digitalcommons.unl.edu/cgi/viewcontent.cgi?article=5833&context=libphilprac 

[6] J. Buolamwini, “Actionable Auditing: Investigating the Impact of Publicly Naming Biased Performance Results of Commercial AI Products – MIT Media Lab,” MIT Media Lab, 2019. https://www.media.mit.edu/publications/actionable-auditing-investigating-the-impact-of-publicly-naming-biased-performance-results-of-commercial-ai-products/

[7] MARY LOUIS and MONICA DOUGLAS, on behalfofthemselves and similarly situated persons, and COMMUNITY ACTION AGENCY OF SOMERVILLE, INC, v. SAFERENT SOLUTIONS, LLC, and METROPOLITAN MANAGEMENT GROUP, LLC, vol. Case No. 22cvI 0800-AK. Available: https://www.justice.gov/crt/case-document/file/1562776/dl

[8] A. Ng, “About Andrew Ng ,” andrewng.org, https://www.andrewng.org/about/ (accessed Apr. 15, 2025). Available: https://www.andrewng.org/about/ 

[9] T. Cooper, A. Dwarkin, D. Hosmer-Quint, and A. Pescovitz, “Retiring life tenure: On term limits and regular appointments at the Supreme Court,” Retiring Life Tenure: On Term Limits and Regular Appointments at the Supreme Court | Cardozo Law Review, https://cardozolawreview.com/retiring-life-tenure-on-term-limits-and-regular-appointments-at-the-supreme-court/ (accessed Nov. 4, 2024).