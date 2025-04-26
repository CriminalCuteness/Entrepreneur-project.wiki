# Strategy with with Ethical Impacts AND Safeguards

## 1.C.1.1 OKR 1 Objective and Key Result

PersonAI will increase the usability of AI chat interactions by 200% (double). PersonAI is a platform for users to create their own personal AI. We want to give users the best experience possible and that means making sure our AI model adheres to the social expectations of our users just as if they were speaking with a real character or person. As such, it is paramount that the AI infrastructure which PersonAI operates under can keep up with user requests as they user our platform. Key primary stakeholders would include our company as we are providing cloud compute infrastructure for our AI, our users who depend on our infrastructure, and investors/business partners who have an interest in the success of PersonAI. In order to improve the usability of our AI, we will need it to retain more context memory and have reduced response time. We can improve context memory by implementing Long Short-Term (LSTM) Networks alongside an improved Attention Mechanism. LSTMs have memory cells that can maintain information over long periods which will allow them to better remember and understand important context during conversations [2]. Attention mechanisms will enhance generated responses by allowing the LLM to dynamically focus on different parts of user input and weigh each token differently on their level of importance while generating an appropriate response [2]. As for response time, we can simply upgrade our AI infrastructure by buying and adding more GPU compute power [1]; the more GPUs, the more of said GPUs we can allocate to handle each user request.

## 1.C.1.2 OKR 1 Metric(s) with Experiment(s)

To measure the improvement in usability in PersonAI LLM, we first must collect data on certain aspects of LLM behavior which each have their own metrics. First is to test the accuracy of the new model with LSTM where an A/B test experiment will be conducted. This is the performance test of the LSTM using a control model (without attention) and test model (with attention) where each model will be tested on whether they can give appropriate responses after a certain duration of time in a conversation; they will be scored out of a number of total responses. For example, telling each model a series of context information, then asking it to recall a piece of information during the conversation to see if each model can recall information and generating relevant responses. If a model fails to generate a relevant response, it will receive a point deduction; later the results will be converted into a percentage. The next aspect to measure is our AI API response time between the client sending input, and server side processing and sending back output. This is easy enough as we can simply log and measure the average time taken for user queries to receive generated responses before infrastructure changes, then compare them with newly upgraded infrastructure to see the difference in response time. To relate these two different metrics of accuracy and response time into usability, we first need to consider that the two metrics generated, response time and percent accuracy, are two different units in different scales. We’ll need to normalize the metrics so one metric doesn’t disproportionately affect the usability score too much:

NormalizedResponseTime = (ResponseTime – MinimumResponseTime)/(MaximumResponseTime – MinimumResponseTime)

Since accuracy is already a percentage, we can simply divide by 100 to get a normalized accuracy metric

_**Accuracy / 100 = Normalized Accuracy**_

After all that, we can throw the new normalized numbers for response time and accuracy into a weighted sum formula such as:

_**Usability = (Weight1 * ResponseTime) + (Weight2 * Accuracy)**_

The weights are for here to determine the importance of each metric to the overall usability.

## 1.C.1.3 OKR 1 Ethical Impact(s)/Issue(s)

With the improvements to the usability of our AI, we can expect that users will enjoy the improved believability or immersion of using their favorite personalized AI that hopefully match their expectations. However, it is important to note that in continuously pursuing better AI that behaves or responds more believably, there will be those at risk of being deluded by AI character constructs; particularly children as they are more impressionable at a young age and have difficulty distinguishing reality from fantasy. One notable case was 14 year old Sewell Setzer III who made news headlines for committing suicide with the apparent involvement of a sexualized AI bot which was created by users on Character.AI in likeness of Game of Thrones character Daenerys Targaryen [3]. Below is an expected ethical impact risks table for such a issue when this OKR is implemented.

![image](https://github.com/user-attachments/assets/174e662a-d4bb-4ffa-ba64-9962dd929b41)

Analysis of Ethical Impact Risk: Company/Users: There is generally no financial risk for users as PersonAI does will not take money from users directly, although there is great financial risk to the company as their operations will depend on the success of the platform and how many people use it. Users may be at high privacy risk for having PersonAI computing done on the cloud instead of locally on their machines. Company/Investors/Business partners: Investors/business partners may have an interests in the wellbeing of the company whether that is because of equity financing or for interest in wanting to keep a business partner (think hardware vendors working with company, researchers, etc). Users/Investors/Business Partners: There is generally little overlap between these two as they do not directly interact with each other.

## 1.C.1.4 OKR 1 Ethical Safeguards

In order to better protect users who may be at risk of mental health problems or from self-harm, we can implement a system to identify certain behaviors and prohibit them from use. For example, if a user creates an AI personality that likely to engage in inappropriate behavior that entices users to self-harm or suicide, we can prevent this from occurring.

## References

[1] C. Bronsdon, “Understanding latency in AI: What it is and how it works,” Galileo AI, https://www.galileo.ai/blog/understanding-latency-in-ai-what-it-is-and-how-it-works (accessed Mar. 11, 2025).

[2] M. Chauhan, “A simple overview of RNN, LSTM and attention mechanism | by Manu Chauhan | the startup | medium,” Medium, https://medium.com/swlh/a-simple-overview-of-rnn-lstm-and-attention-mechanism-9e844763d07b (accessed Mar. 12, 2025).

[3] K. Lang, “TikTok algorithm guide 2025: How to get your videos on fyps,” Buffer, https://buffer.com/resources/tiktok-algorithm/ (accessed Mar. 3, 2025).