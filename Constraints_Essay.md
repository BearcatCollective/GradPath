# **GradPath** 

**Team Members:** Abhishek Rautela, Oriana Hernandez, Michael McFarland, Ian Collamer 

Revised November 29, 2026 to match our Ethics Statement. Audits are now read in the browser and never uploaded, GradPath builds one plan the student can edit and we added the Legal and Diversity and Cultural sections.

## **Economic** 

Economic constraints factor into GradPath because our goal is to complete the project with a budget of $0. Because of this, we plan to use free or open-source tools and the Microsoft Azure free tier for hosting. This creates a trade-off because keeping the project free may limit its storage and processing power, making it harder to support many UC students at once. 

## **Professional** 

Professional constraints factor into GradPath because creating accurate graduation plans requires knowledge of UC's degree requirements and advising process. We chose a UC academic advisor as our project advisor because they have experience helping students plan courses and meet graduation requirements. We can't access UC's internal systems like Catalyst, so GradPath uses the degree audit each student loads themselves and the public UC course catalog, and our advisor gives us the co-op rules and major maps. 

## **Security** 

Security constraints factor into GradPath because degree audits have private academic information in them. GradPath will not require user accounts, and the audit is read in the student's browser and never uploaded to our server. The parsed courses and the plan stay in that browser tab until it is closed or the student clears them. This means there is no student data on our server that could be exposed, but it also means returning users need to load their degree audit again. 

## **Ethical** 

Ethical constraints factor into GradPath because UC students may rely on its recommendations when making decisions that affect their graduation plans. GradPath will follow UC's official prerequisites and course availability as well as the advice of our advisor, and it will make it clear that the system is an advising aid and not a replacement for an academic advisor. It builds one plan from the student's preferences which the student can then edit. Students are asked to check the plan with an academic advisor since no plan is guaranteed to meet graduation requirements. 

## **Legal** 

Legal constraints factor into GradPath because it is built on other people's code and data. Our code uses the MIT license so we only use dependencies with compatible licenses and avoid GPL-family packages. UC owns its course catalog, so our rewritten scraper will follow UC's robots.txt and only check pages that changed (the prototype doesn't check robots.txt yet), and we credit UC and don't republish the catalog in bulk. A degree audit is part of a student's education record and GradPath never receives one since it is read in the browser. This creates a trade-off because staying inside these limits means we can't connect to UC's systems or save anything for students. 

## **Diversity and Cultural** 

Diversity and cultural constraints factor into GradPath because UC students don't all plan their degrees the same way. The first release only covers CS students since every major has its own requirements and co-op rules, and transfer students may not have a degree audit until their admission is final. Plan editing has to work with a keyboard as well as drag-and-drop so students who can't use a mouse can still change their plan. Students who see an advisor less often may trust GradPath's plan more, so the site tells every student to review their plan with an advisor. This creates a trade-off because keeping the first release small lets us test it properly, but it leaves out students outside CS until later releases. 
