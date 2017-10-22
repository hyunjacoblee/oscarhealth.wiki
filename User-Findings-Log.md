### 10/22/17 - Still Adding Content 

### 10/16/17
**Mike Merrill - Data Scientist at Health Rhythms**

Background: Health Rhythms is a NYC startup that measures behavioral rhythms in a non-intrusive way (i.e. passive monitoring) that leads to early detection of mental health changes. Heath Rhythms builds customized solutions for healthcare systems and pharmacies. Direct to consumer applications are currently being built, but not consumer ready. Health Rhythms has been a research-based organization up until this point.

* Regarding our product:
  * Mike validated our thinking and supported our product.  We discussed what data is most useful to capture from patients and the best way to capture that data. Mike shared an open source framework (AWARE) that we can use to integrate mobile sensing into our system. 
  * Shared suggestions on how to improve routine or help patients “snap back” into a pre-established routine.
  * Note of caution. The product will not be perfect. A computer can’t replace psychologist. The Health Rhythm system has a high number of false-positives and vice versa.
  * EMR integration is critical, but difficult. FDA just approved first method of digital intervention for substance abuse. 
* Regarding our use case:
  * Routine is incredibly important for patients suffering from bipolar disorder. To remain stable, clinicians recommend waking up at the same time and eating at the same time everyday.
  * “Social Rhythm Therapy” is the concept at the core of Health Rhythms and in many ways our proposed product solutions. 

**Reddit Users from /bipolar and /bipolarreddit**

BACKGROUND: Active users from /bipolar and /bipolarreddit subreddits (forums) on the website Reddit. The forums are dedicated to bipolar related issues and serve as online support communities for those affected by bipolar disorder to ask questions, give advice and share experience.

* Regarding our product: 
  * Generally, the users provided positive feedback on our idea of passively monitoring key data items and minimize manual patient input. One user, however, expressed concerns regarding data protection and privacy.
  * One user suggested implementing a mechanism to actively engage the user to participate through well-defined questions and reminders rather than expecting the user to go on the app and input data.
  * One question we frequently received was about the patient’s motivation to use the app. The users’ answers suggested that there are patients who are motivated to take care of themselves.
  * Some other data items to consider: daily calories intake, hygiene, daily activities, appointment dates, docs notes, work schedule
  * One user suggested a reflective style account that emphasize progress to cheer up the user on bad days.
  * Another suggestion was to have a monitoring mechanism for suicide and self harm. 

**Charlotte Elkin - Social Worker at Oscar Health Clinic**
* GENERAL BACKGROUND: Oscar Health has opened a full-service primary care center located in downtown Brooklyn. They deliver comprehensive primary care for all Oscar Health members, including physicals, check-ups, urgent care services, basic mental health services, and support for complex conditions. 
* OSCAR HEALTH CLINIC - MENTAL HEALTH BACKGROUND: 
  * Oscar Health Clinic is has a mental health integrated-care level of 4. 
    * Level 4: Close Collaboration in a Partly Integrated System
    * Mental health and other healthcare providers share the same site, and they have some systems in common such as scheduling or charting. 
    * There are regular face-to-face interactions among primary care and behavioral health providers, coordinated treatment plans for difficult patients, and a basic understanding of each other’s roles and cultures. 
  * Charlotte regularly interacts with the other primary care physicians in the Oscar Health Clinic. Many of the patients she works with have been referred to her by the clinicians at the clinic. Similarly, she interfaces with the clinicians to ensure that her patients have a positive experience during appointments. 
    * One of her patients, a rape victim, was going to have a GYN checkup. Charlotte offered to sit in on the appointment in order to give reassurance. 
* Regarding our product: 
  * Charlotte was concerned over the liability and responsibility that would result from constant passive monitoring
    * “What if I don’t catch that one data point that caused a manic episode?”
    * “Would this put me on call with the patient 24/7?”
    * “Could there be an intermediate member that facilitates and analyzes this data?”
  * Something that Charlotte makes clear with her patients is that the ownership is on them to reach out in times of need and make appointments with her. 
    * This application could cause a role reversal, in which patients could be under the misunderstanding that providers will definitely reach out to them in the event of a serious problem, and it would not be necessary for them to do so.
  * Regarding technology in general:
    * Her current means of communication with patients outside of the visit include emails and messaging through the Oscar Health App
    * She wants to be in contact with patients outside of the office if:
      * They are at risk for danger
      * They are at risk for being dangerous to other people 
    * Any technology is better than nothing
      * The more people have access to education on mental health, therapeutic services, or wellness information, the better. 
    * However, technology cannot replace the human interaction that can be extremely successful for the treatment of mental health. She believes that many mental health problems can stem from lack of human interaction, much of which has been caused by the uptake in technology. 
    * We should technology in order to assess, monitor, and evaluate mental health issues, but we should not use it for treatment purposes. 


### 10/01/17
**Interview 1: Chip Stine– Oscar Health**

Background: 
Chip works at Oscar Health in order to coordinate and manage the behavioral health service partnership with Optum. Not only did he provide us with feedback on our product idea, and he gave us better insight to Oscar Health’s coverage of behavioral health.

Oscar Health and Behavioral Health: 
* Blog Post: https://www.hioscar.com/news/your-mental-health-resources-at-oscar
* Plan Benefit Details: https://www.hioscar.com/plans/
* Oscar Health outsources mental health services to Optum.
* Chip deals with the relationship with Optum and Oscar Health. 
* There are around 20 behavioral health calls per week at Oscar Health (not a large number).
  * Chip offered to provide further data on exact use within the company
* In order to maintain a high quality of care, Oscar Health will intervene with problems within Optum’s care. However, most things are pushed directly to Optum.

On Our Product: 
* HIPPA – We need to gain access to a patient’s private/confidential information. 
  * Chip suggested that we dig a bit deeper into this policy to confirm the legality. 
* Currently, informal caregivers are mainly engaged in patient outreach with the permission from the patient.
* Chip was not aware of the recent trend in the mental health space, which involves primary care physicians being more involved in mental health services in comparison to before.

Major Pain Points Faced by Oscar Users: 
* Because mental health specialists have different administrative staff in comparison to doctors, making appointments with these specialists can be very difficult.
* Clinical guidelines within mental health are shifting more frequently.
* There are many different types of “specific therapy” that are recommended to patients
* However, when these therapies are brought to Optum, they claim that these therapies are not clinically proven, so they wouldn't be able to execute them. 

**Interview 2: JP Pollack- Cornell Tech**

Background: 
JP Pollack is a senior researcher in-residence at Cornell Tech. He developed the Photographic Affect Meter (PAM), a digital assessment of emotional state that is used widely in clinical and behavioral research and industry. He provided feedback on the current mock up of our product, as well as provide insight into user-based design for clinical products.

On Our Product: 
* Focus on tackling a small problem first and incrementally expand the functionality. 
  * In our case, this means focusing on patients, informal caregiver, and provider interfaces.
* He recommends that we use PAM for the patient-side of the application. 
* Through PAM, we can capture (patient’s perspective):
  * Patient mood
  * Activities of daily living - narrow down by having frequently chosen items instead of having a full item list. 
  * Can adjust the frequency of questionnaire based on the patient’s condition. 
  * How did you sleep? 
* However, on the informal caregiver side, we could use a completely different framework, similar to the one that we have already built. 
* On the informal caregiver side, we could capture:
  * Mood of the patient
  * manic/depressive/stable state of the patient
  * Objective number of hours slept
  * Possible triggers
  * Logs of specific episodes 
  * Check out HealthRhythms, CBT Apps (myStrength)
* He recommends that instead of comparing the information between patient and caregiver, we combine the data into something that will provide further context for the provider.
* On the provider side, we should create a easy-to-understand dashboard:
  * We should only include the negative incidents because it makes it easier for doctors to quickly see. 
  * Check out Limber
* Another possibility: Passive Monitoring?
  * Aware can check whether or not a patient is compulsively checking their cell phone
  * Wearables?
* Further Resources: Check out mResearchKit; tools from Small Data Lab might be helpful.

**Interview 3: Fred Muench - Northwell Health**

Background: 
Frederick Muench, PhD, is the director of Digital Health Interventions at Northwell Health in Behavioral Health and Psychiatry. Fred is a clinical psychologist who focuses on digital health research and implementation to help understand self-regulation failures and how to intervene at the right moments with special emphasis on its application in the addictions. http://www.feinsteininstitute.org/our-researchers/frederick-muench-phd/

On Our Product: 
* His thoughts on engaging informal caregivers:
  * Not a lot of apps for mental health engage informal caregivers. 
  * Concerned about truthfulness of data informal caregivers provide. 
  * Informal caregivers of bipolar and schizophrenic patients are motivated to help. We can use their level of motivation. 

His thoughts on the provider side:
* He expressed concerns about getting the doctor to use the app given their time constraint and the ample amount of existing data. So he thinks targeting patient and their informal caregivers as main users might be more productive. 
  * The scope of the app (bipolar) may be too narrow for the doctor to be interested in using the app specifically. Catering to more mental health conditions may incentivize them to use the app. 
  * Specialists who deal with these type of high-risk patients on a regular basis would be more interested, rather than a typical psychiatrist who may also see people who are less at risk (people with anxiety and depression). 
  * Providers would be interested in this application for:
    * High-Risk Patients with potential chance for relapses
      * Predictors of relapses, such as:
        * how many times they call other people, impulsive checking of cell phone 
        * Changes in speech, more superficial conversations
     * Patients’ triggers
        * Alcohol, sleep, etc
     * Patients who have multiple disorders 
  * The adoption of medical technologies and applications is very slow. 
    * Currently, the systems are not set up to integrate third party technologies.

What to do Next:
* He suggested speaking with Tanzeem, Co-founder of HealthRhythms.
* He recommended conducting research on existing apps and their functionalities.
* He shared his experience with dealing with the HIPAA compliance issues when he developed his care text messaging system for substance abuse individuals. 


