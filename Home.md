1. **Final Artifact links**

1.1 [Abstract](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/abstract/Nocturnal-Navigator-Abstract.txt)

1.2 [Poster](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/Nocturnal%20Navigator%20Poster.jpg)

1.3 [Lightning Talk](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/lightning-talk/NocturnalNavigatorLightningTalk.pptx)

1.4 [Project Management](https://trello.com/b/uZL7NpOm/team12-dream-interpreter)

1.5 **Video Link**

2. **Requirements**
2.1 Key User Stories

| User story | Status |
| ---- | ---- |
|As a general user, I would like to use the app on my phone, so that I can input right when I wake up. | Completed *Shallow Trench |
|As a general user, I would like a log feature ( a history feature of 100+ dreams) so that I can view my previous dreams and their interpretations. | Completed *Shallow Trench |
| As a general user, I would like to create an account so that everything I input is confidential. | Completed *Shallow Trench |
| As a general user, I want to be able to revise my prompts and iterate so that I can get a more accurate image/interpretation. | Deferred |
| As a general user I want a graphical analysis of my dreams, so that I can see trends over time. | Removed |
| As a researcher and a general user, I would like to be able to upload my sleep data(heart rate, quality of sleep etc.) to each dream so that I can better understand how dreams relate to sleep quality. | Removed |

2.2 Requirements Analysis Artifact- [Abstract including changes to original project](https://github.com/CSC4790-Fall2024-Org/Dream-Interpreter/wiki/Project-Abstract)

3. **Scope Adjustments** The project was originally planned to be the continuation of our web app dream interpreter, but as a mobile app. Additionally, we hoped to create a log feature which could store dreams for a user and allow them to view previous dreams. As such, we would need a backend with account authentication. Transferring the app and debugging took most of our time, which forced us to reduce scope on the user feature. Instead of being fully secure and allowing login from all users, the app allows for only project owners to have an account at this time. This helped us focus on the user experience and leave security for once the features were finalized.

4. **Risks** (from Trello)

4.1 A risk be User satisfaction because dream interpretation is highly nuanced and individual-specific, it might be difficult to generate accurate dream representations in video/analysis with consistency. The severity would be high if the software isn't producing good content then users would get bored and leave. To prevent this we could use user feedback and test the accuracy of out outputs to actively improve our application.

4.2 A risk would be an AI failure because depending on the AI tool we use, there is a possibility that the tool changes or gets shut down making our app dysfunctional or altogether nonfunctional. Offline periods for an AI tool would also lead to offline periods where our software would not be able to run properly. The severity is high because it would make users unlikely to use our application if we cant provide consistency. A strategy would be that we can experiment with multiple AI tools to have backups in place in case the tool we choose fails.

4.3 Data privacy is another risk because people may use the app as an external journal and they don't want people to know personal information about them. Likelihood is low because there wouldn't be any real incentive to intercept someone's data. However, the severity would be high because consumers would lose trust in our security and ultimately refrain from using the app. To prevent this we could add 2FA and use encryption processes to secure data.

5. **Design** 

5.1 The design diagram shows the user logging into the app on their phone which is based on an Expo React Native framework. From there, supabase authenticates the user and connects to the Postgres backend to retrieve stored dreams. The Gemini and Gooey pages call to the abstraction layer, which in turn calls on the Gemini and Gooey APIs. Gooey returns a link to an animation, which is immediately stored in supabase's Postgres database. Gemini returns text, which is formatted and shown to the user and stored on the database. GitHub is used for coding and updating the app.

5.2 [Design Diagram](https://github.com/CSC4790-Fall2024-Org/Dream-Interpreter/blob/dev/FinalArtifacts/Screenshot%202024-12-11%20161938.png)

6. **Implementation**

6.1 Development Environment- Link to the tech stack wiki entry for your project and the development tools you used. If you have
more than one repo, be sure to identify the purpose and URL of each one

6.2 New content – Briefly explain any obstacles you encountered during implementation and how you
resolved them. Several teams already documented these to some degree; if so, link to the wiki
entry or issue.

6.3 Code Samples
Link to two or more small code snippets for key aspects of your project. Ones that show how you
resolved the challenges in 6.2 are particularly relevant. These may be sections of a file or a
particular commit. You may also just copy in the code section (be sure to format it using the “triple
backtick”).

6.4 User Interface
Link to two or more screenshots for the user interface of your application. 

7. **Testing**

7.1 Test Scenarios
Link to the table of test scenarios from Release 3, and update with the current status (pass/fail).

7.2 Alpha Test Results
Link to the alpha test report from your Release 3 artifacts.

7.3 Known Issues
List any known issues (bugs) for the application by linking to the issue numbers.

8. Future Plans for the Project
New content – Briefly indicate where you’d like to go next with the project. Will you continue it as a
hobby project or possibly an independent study? Do you plan to release it to market? Would you
permit future Senior Projects students to continue your project?

9. **Project Retrospective**

9.1 We set our scope well and were able to achieve most of our goals we set out at the beginning of the semester. Our product works as intended and fulfills many key user stories. We learned about how cross-compatibility can be challenging and we have to check more requirements than you would think. We also stayed consistent with our progress. The timeline of the project could be improved: even though we finished everything on time, in the optimal scenario, we would not have as much work left for the last minute. This was due to unexpected technical difficulties that arose due to the Expo update.

9.2 2053 was very useful for giving us the background in Expo/React Native. This helped us switch to Expo quickly at the start of the semester and we were able to build on our skills as we developed the product. 4480 was helpful in understanding the backend database requirements, we were able to easily create our SQL schema on Supabase which made our backend development more streamlined. 4700 was obviously very useful as this was the first half of our project and helped our team to establish Agile principles and teamwork. Further, we were better able to plan our next steps and gain a better understanding of our timeline and scope due to having worked on the project in 4700 previously.

9.3 Make sure to prioritize requirements engineering- plan ahead, chart out steps, and assign tasks. This will make you more able to stay on track over the semester. Further, aim to start early as often as possible.