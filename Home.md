Welcome to my wiki, where I keep track of things that I found relevant at some point in my past. Some people call this my knowledge archive, or **Manager Readme**. Are these things relevant today, who knows /shrung

## Things about me:

### How I Lead
Here are some metrics I claim to care about. I track these as best as I can: engineer happiness, ambition to innovate, spare capacity, number of issues sourced from package updates/vulnerabilities/features delivered, positive customer experience feedback.

### Leadership principles
Everyone cares about something, first and foremost I care about:
* Transparency
* Accountability
* Adaptability
* Sustainability

### How I measure a team's success
These are the important metrics: engineer happiness, ambition to innovate, spare capacity, number of issues sourced from package updates/vulnerabilities/features delivered, positive customer experience feedback. The deep dive on these is [expanded in this article](https://medium.com/teaminator/measuring-team-success-f205aee99dd7).

While they are not easy to measure, you get what you measure. So measure what you want.

## Great knowledge sources

[Warren's Recommended Reading List](https://github.com/wparad/reading-list/blob/main/README.md)
### AWS
* [Building your AWS account strategy](https://getstarted.awsworkshop.io/)
* [Connecting to RDS using SSM](https://aws.amazon.com/blogs/database/securely-connect-to-an-amazon-rds-or-amazon-ec2-database-instance-remotely-with-your-preferred-gui/) ([Alternate instructions](https://www.element7.io/2021/01/aws-ssm-session-manager-port-forwarding-to-rds-without-ssh/))
* Debugging a container in Fargate - `aws ssm start-session --target="ecs:${ClusterName}_${TaskId}_${ContainerRuntimeId}"`
* [Data transfer costs](https://www.duckbillgroup.com/blog/understanding-data-transfer-in-aws/)
* Log in to ECR repo: `aws ecr get-login-password | docker login --username AWS --password-stdin $ACCOUNT_ID_HERE.dkr.ecr.us-west-2.amazonaws.com`
* [Enabling SSM on EC2](https://dev.to/aws-builders/how-to-set-up-session-manager-and-enable-ssh-over-ssm-43k9)
  * [SSM for EC2 needs to have access to internet](https://repost.aws/knowledge-center/ec2-systems-manager-vpc-endpoints)
* [How much memory to allow to AWS Lambda](https://www.sentiatechblog.com/aws-re-invent-2020-day-3-optimizing-lambda-cost-with-multi-threading)
* There is zero reason to EKS, but if you were going to, please set it up [like this](https://www.qloudx.com/nginx-ingress-controller-for-amazon-eks-frequently-used-annotations/) - What I do instead is make the Service a type: NodePort, which doesn't tell the cloud controller to create a load balancer, configure some static ports that end up being opened on the nodes, then point a target group at those ports outside of Kubernetes.
* [Lambda Example payloads for every service](https://docs.aws.amazon.com/lambda/latest/dg/lambda-services.html)
* [Should I use Lambda Graviton ARM?](https://aws.amazon.com/blogs/apn/comparing-aws-lambda-arm-vs-x86-performance-cost-and-analysis-2/)
* [AWS Lambda cold start continuous analysis](https://maxday.github.io/lambda-perf/)

![image](https://user-images.githubusercontent.com/5056218/212574146-900fe1f3-bbc2-4e5d-83f2-4611a2666999.png)


### Reading articles
* You won't be punished for a [Good Culture](https://www.fmlainsights.com/how-does-an-employer-respond-to-an-employee-with-a-terminal-illness-and-who-doesnt-have-long-to-live/)
* Bad engineers are promoted, but it isn't their fault [Details here](https://medium.com/@bdcroteau/delusions-in-tech-87f6571ced89)
* How tech debt costs a company millions [automated trading fail](https://dougseven.com/2014/04/17/knightmare-a-devops-cautionary-tale/)
* [Reusable growth model](https://docs.google.com/spreadsheets/d/1qkkpgvhB6sq0FTfZXtNhhXSBBp5xbZIGQFttGHg7YFI/edit#gid=0)
* [If you do not need to communicate, don't](https://phys.org/news/2019-01-ants-megaprojects.html)
* Developers don't know security - [If you want I will store the password encrypted](https://dl.acm.org/doi/fullHtml/10.1145/3290605.3300370)
  * [Why Do Developers Get Password Storage Wrong?](https://dl.acm.org/doi/fullHtml/10.1145/3290605.3300370)
  * [Archive.pdf](https://github.com/wparad/wparad/files/8056850/If.you.want.I.can.store.the.encrypted.password.A.Password-Storage.Field.Study.with.Freelance.Developers.pdf) [Archive2.pdf](https://github.com/wparad/wparad/files/8069392/Naiakshina_Password_Study.pdf)

* Dedicating time to engineering effectiveness is critical for success of a larger organization: http://www.gigamonkeys.com/flowers/
* [Questions to ask in interviews](https://www.keyvalues.com/culture-queries)
* [Don't say hey in Slack async chat](https://www.nohello.com/) - No Hello.com
* [Employee's deciding their own salaries](https://hbr.org/2011/12/first-lets-fire-all-the-managers) [Morningstar](https://www.morningstarco.com/) tomatoes and Buurtzorg
* [Why receiving positive feedback is challenging](https://theoatmeal.com/comics/brain_compliments) - (Hint: It's not your fault)
* [How to lose a lot of money in 45 minutes](https://specbranch.com/posts/knight-capital/) - The automated stock trading disaster.

### Engineer Organization technical evaluation
* [Advice on how to do a technical eval](https://blog.langworth.com/tech-eval)

### Team Management
* [Scrum isn't effective](https://blog.pragmaticengineer.com/project-management-at-big-tech/)
* Why [estimation is always wrong](https://erikbern.com/2019/04/15/why-software-projects-take-longer-than-you-think-a-statistical-model.html)
* And [Relative estimation size is irrelevant](https://www.diva-portal.org/smash/get/diva2:881296/FULLTEXT01.pdf)
* And even if you do estimate and plan, [you deliver more by delivering better](https://itamargilad.com/velocity-vs-impact/)
* Why estimates are off, [California San Francisco to LA trip](https://www.quora.com/Why-are-software-development-task-estimations-regularly-off-by-a-factor-of-2-3/answer/Michael-Wolfe) from Quora.
* [Breaking up EM, PM, and architect responsibilities](https://larahogan.me/blog/team-leader-venn-diagram/)
* [How to interview](./The-Interview-Process)

### Leadership and People Management
* [Conditions for improvement](https://medium.com/@royrapoport/the-five-conditions-for-improvement-20909f856dab)
* [1-1 Questions](https://jasonevanish.com/2014/05/29/101-questions-to-ask-in-1-on-1s/)
* [How to the coding interview](https://freakingrectangle.com/2022/04/15/how-to-freaking-hire-great-developers/)
* Even the DoD has better agile practices than your team - [DIB Guide -Detecting Agile BS](https://github.com/wparad/wparad/files/9003511/DIB_DETECTING_AGILE_BS_2018.10.05.pdf)
* [How to give a compliment is a skill](https://theoatmeal.com/comics/brain_compliments)
* [The Culture Map - Country Spectrum](https://user-images.githubusercontent.com/5056218/202873145-366c7355-4ec2-4e72-a10d-b6922c548be2.png)
* [Great example of a Manager ReadMe](https://docs.google.com/document/d/1PDh5SGcs9S2nAdpQ0kV9FzKonCawIWvo7b5PObgaZPk)
* Why takers have to be fired -[The dark side of generosity: Employees with a reputation for giving are selectively targeted for exploitation](https://www.sciencedirect.com/science/article/abs/pii/S0022103123000604)
* [How to actively sabotage productivity](https://erikbern.com/2023/12/13/simple-sabotage-for-software.html)
* [What Google Learned From Its Quest to Build the Perfect Team](https://www.nytimes.com/2016/02/28/magazine/what-google-learned-from-its-quest-to-build-the-perfect-team.html). [PDF](https://github.com/user-attachments/files/15742824/What.Google.Learned.From.Its.Quest.to.Build.the.Perfect.Team.-.The.New.York.Times.pdf)
* [What makes Ted Lasso a great leader](https://www.youtube.com/watch?v=i429ScYzwdI)
* [Be selective about glue work](https://www.seangoedecke.com/glue-work-considered-harmful) - See Metcalfe’s law, Reed’s law and Amdahl’s law for the technical reasons why large companies are inefficient.

### Technical related things
* [AWS: Fairness in multi-tenant systems](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/)
* [All progress bars are wrong](https://www.youtube.com/watch?v=CvkOWb1U-LI)
* [Extreme programming practices and recommendations on conventions](https://wiki.c2.com/?CodingConvention)
* [It's important to spend X% of your time improving effectiveness](https://gigamonkeys.com/flowers/)
* [Curated list of falsehoods that programmers believe](https://github.com/kdeldycke/awesome-falsehood)
* [HTTP/3 + QUIC](https://www.smashingmagazine.com/2021/08/http3-core-concepts-part1/)
* [Polymorphism is literally the worst and so are most clean code related suggestions](https://www.youtube.com/watch?v=tD5NrevFtbU)
* [Foreign keys are bad](https://planetscale.com/docs/learn/operating-without-foreign-key-constraints)
* [Why software programming class inheritance is wrong](https://www.youtube.com/watch?v=wfMtDGfHWpA&t=5s)
* [Building complex queries in REST is hard](https://www.moesif.com/blog/technical/api-design/REST-API-Design-Filtering-Sorting-and-Pagination/)
* [Maybe don't use graphQL](https://bessey.dev/blog/2024/05/24/why-im-over-graphql/)
* [Evaluating and improving code readability](https://seeinglogic.com/posts/visual-readability-patterns/)
* [Postal's Law: or why "be liberal in what you accept" is wrong](https://www.ietf.org/archive/id/draft-iab-protocol-maintenance-05.html)
* [Formal Verification and Automated Reasoning](https://www.amazon.science/research-areas/automated-reasoning)

### Security advice
* [Intermediate: assumptions not to make](https://gotchas.salusa.dev/)
* [MDM and Domain joined machines are really bad](https://blog.redteam-pentesting.de/2024/bitwarden-heist/)
* [Security Domains](https://github.com/wparad/wparad/assets/5056218/ef4e3311-a1a2-4b4f-a77c-5dbf622be45f) - [There is more than red and blue teams](https://hackernoon.com/introducing-the-infosec-colour-wheel-blending-developers-with-red-and-blue-security-teams-6437c1a07700).
* [Security areas](https://github.com/wparad/wparad/assets/5056218/8426d852-edeb-4c53-8a5c-b4a34b255ca6)
* [Billing and access control don't mix](https://arnon.dk/why-you-should-separate-your-billing-from-entitlement/)
* [Comparison of authz policy languages](https://github.com/trailofbits/publications/blob/master/reports/Policy_Language_Security_Comparison_and_TM.pdf)

### Product Management
* [How to build a strategy](https://productify.substack.com/p/this-is-only-strategy-framework-you)
* [How to not roll out a pricing change by Patreon](https://www.fishmanafnewsletter.com/p/how-to-land-a-pricing-change)

### Startup related advice
* [How to communicate at the right level for your audience](https://github.com/wparad/wparad/assets/5056218/68712411-3697-4272-9f21-6dd2e10dc778)
* [Expected next action for your startup](https://github.com/user-attachments/assets/1a5cbcc6-07c8-4ae5-ade8-f274026eaff6)

### Run an Audit - Reminder to review - checklists
* [The SaaS CTO Security Checklist](https://www.goldfiglabs.com/guide/saas-cto-security-checklist/)
* [Security Language Audit](https://docs.google.com/document/d/1qhCJbgvaZPAHwMvayOrWCMwTfDMcZXpTBtKigau1FFg)
* [Engineering Due diligence audit](https://blog.langworth.com/tech-eval) 

### Some relevant jokes on modern humans
* [Definition of heretic](https://www.theguardian.com/stage/2005/sep/29/comedy.religion)

### Tech Parodies
* [Interviewee trips up interviewer](https://aphyr.com/posts/341-hexing-the-technical-interview)
* [Simplicity in Security is better](https://max.levch.in/post/724289457144070144/shamir-secret-sharing-its-3am-paul-the-head-of)

### Some things about ASD
* [Effect of advertising on item selection](https://journals.sagepub.com/doi/full/10.1177/0956797617694867)
* [ASDs](https://neuroclastic.com/its-a-spectrum-doesnt-mean-what-you-think/)

### Unrelated science articles
* [Plasma Filaments not dark matter](https://wefunder.com/updates/159724-plasma-filaments-not-dark-matter-rule-the-outer-galaxy)
* [Million Monkey Typewriters](https://www.bbc.com/news/technology-15060310)