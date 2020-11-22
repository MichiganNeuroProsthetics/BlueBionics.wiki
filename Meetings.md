 # August 27, 2020 - Initial meeting
## Next steps

* (stef) invite to next meeting
* (stef) add everyone to google drive + slack
* (max) get folks access to github instance
* (greg) put notes in github wiki
* (max) put lit search in the google drive (tech, models, etc.)
* (allison) docs and QA / QC for existing use case
* (george, rupert, george) bull pen of people in make good collective
### Next meeting
* QA / QC - deep dive


## Mission + goals

* Open-source designs so anyone can 3D print + use them themselves
* Gap analysis: For-profit companies have high margins but the capabilities to build those same items are making those items accessible.  ACCESSIBILITY.

### Distributed Manufacturing + Train the Trainer model - can those same disabled people be the ones to do this work (distributed manufacturers). Similar to the Enable model. One of the manufacturers could also be this group at U of M.  So then people can both:
* Build it themselves if they have access to the 3D printer
* Buy it locally from a manufacturing partner
* Examples + places to learn from this model
  * https://gitlab.com/gosh-community/open-science-hardware-collective/project-management-stuff/-/boards/1518373
  * https://forum.openhardware.science/
  * Habitat for humanity
  * Look at traditional distribution models
  * Quality trademark + traceability information

There is long-term interest from the team itself - not a one-off project!!!  Long term
* Upper arm prosthetics
* Improving the designs
* Other prosthetics

### Market
* Risk analysis, possibility to get designed as a device
* Telling the user the risks
* Understanding the total risks
* Understanding the legal risks
* DFMEA, EULA

## Organizational + legal

QA / QC, design version control over space and time
They can’t ‘sell’ their product because of their status through U of M and don’t have license to do so.

Organizational structure - what structure should we use?
* To start you can work as a fiscal sponsorship.  Fiscal sponsor options
  * A2Geeks: mckartha@gmail.com, rdburns@gmail.com, thea.augustina@gmail.com
  * Rotary: (Rupert’s wife?)

Is it possible to get it covered by insurance?  How would that work?

Applicable standards (not directly discussed, but just for reference)
* IEC/EN 60601-1, 60601-1-2, 60601-6
* ISO 14971
* IEC 62304

Partnerships
Rotary club, local maker spaces, as example to facilitate both identifying needed kids, as well as a financial transfer which doesn’t cause issues with 

Technical
QA / QC, design version control over space and time
Working with exiii - HACKberry http://exiii-hackberry.com/

Scanner for getting model for silverhand arm

How to distribute technical work
* Lit search for prof’s who can do it.

## Funding Model

How to generate revenue + cover the cost of those who need it.  ← Using a fiscal sponsor will help this because they you can charge directly + distribute funds

“Literature search” what other projects are out there.
 Also other distributed manufacturing models. Who does this?
Maintenance and repair.

Best manufacturing practices
* George can connect you to www.Baru.com 

EMG sensors



# September 5, 2020 - Preliminary QA/QC Discussion

## Tasks
* George: Talk to ISO folks
* Greg: Prepare standards
* Team Leads: Develop onboarding procedures 

## Walkthrough of Documentation
Working with others abroad/remotely
* Professor in China
  * Components came with images and a BOM in the form of a list of links

## General QA/QC
* Model after Dozuki
  * To accomplish this, http://gitbuilding.io/syntax
  * SurveyStack
    * Can add JavaScript and customize as we'd like
* Manufacturer vs User creation
  * Develop with batch creation in mind; don't want to constantly click "next"

We'll want to deviate from Instructables style to avoid overhead and control quality.
* Start with index-card style or use a mural

Instead of going through IEC and ISO, potentially go through DIN manufacturing standards.
* Chiu, Greg

Steps to take throughout the process
* Ex: Prusa spends 25% of time on QC on incoming parts.
* Arduino outputs to check for every build, tests/routines to go through.

Manufacturing will be tackling QA/QC for much of the year
* Develop onboarding procedure for skill development; this would be a perfect time to do so with incoming folks
  * Skill verification and who's signing people off
  * Always consider distributed manufacturing for this as well

Standards galore
* Resume gold to have an ISO standard

# September 5, 2020 - Electronic safety and customization
Potential alternate method for changing modes: orientation switch so that when their arm is down, if they flex, they change modes.

### Mathematical CAD that allows for inorganic shapes more easily
http://www.openscad.org/ - very handy for simple modifications; can import STL files

## Electronics safety
Consider LiFeP: slightly heavier and less energy-dense, but far safer
* Less memory effect in LiFeP
* Protect against overcharging and have protection on the charger and the battery itself; have the chip on our own board to not rely on protection circuitry
  * This allows us to look at the amps themselves; could use Coulomb counter
  * USB-C 5v charging for now, but in future add additional control and move toward 100W charging power

## Bluetooth possibilities

* Remote software updates
* Remote service (esp good for covid) - testing and all that 
* Set motor speed
* Integrate with Google Dot and Amazon Echo (Alexa)
* Keymap movements to specific outputs - this need not be hardwired
* Research purposes / data
  * Interesting to user and useful for therapists
  * Aggregate data into a database from users
    * Times of day used
    * Battery levels at given times
    * How often used
    * Arm flex counter
    * Modes most often used, number of times switched between modes


## Personalization
RGB or EL lighting that you could control via controller (or Bluetooth).
Photoresistors for determining daylight to turn it on (with the option to manually turn it on/off)

(potentially) Tony-Stark-based circle of white lights to light up if someone comes near them - can basically be a flashlight

Embed a phone or have a slot for it

Potentially include a phone charging port - if we get a USB-C port, we could also charge the arm 

Built-in fan or coolant system to prevent the arm from overheating

Fingertip pen or skewer for peeling - custom tools under each fingertip

spi port, ws 2812 for RGB lighting - just setting aside the hardware, same for Bluetooth

### Haptic Feedback
Types of sensory feedback
* Pressure
* Temperature
* Input for flexing
* Touch/pressure
  * To be utmost useful, would need analog input for flexing, but not necessary
Don't want to over-vibrate to create phantom vibration

# September 12, 2020 - 
## Mechanical stress testing
* Analyze energy of torque from motor vs energy from fingers

Set weight limit and specifically what we want and why

Look into other materials further to determine if we can get something lighter while being
* Widely available (if we intend to maintain DIY approach)
  * If not widely available, find alternative that is still structurally sound given the changes we may make
* Cheap
* Printable
  * Again, considering printers at large and our printers available
* Easy to work with
* 

# September 19, 2020
## Sensors
* Potentials for multiple inputs
  * Shotgun arm motion
  * Radial rotation

## Additional features
* RF
* Bluetooth (covered earlier)
* Philosophy behind this and potential for havoc (or just kick it down the line)

## Community creations forum
* General means of enabling this

## Cyberpunk 2077 Outreach
* Scanning the arm

## Mechanical stress testing
* COMSOL
* Means of remotely testing out remotely

# October 10, 2020: Task Management Overhaul
## Manufacturing Issues
* Want to streamline production
  * Epoxying versus mechanical means of locking arm into place
  * Stringing versus gears

## High-level task management
* Create an overall document for this; large-scale Gantt chart with vision and milestone management
  * To do: Switch over to GitLab

## Pizza Button
* Discussion of the design, ordering pizza whenever you press a button
  * Bluetooth integration
  * Tactile button design
  * Outreach to restaurants for sponsorship/partnership

# October 24, 2020: Long-term goals and expansion
## Distributed manufacturing
* Working with specific organizations of interest
  * USC Freehand
  * MakerHand
  * Cornell (specific students)
  * MIT (specific students)
* Reaching out to individuals to have them follow our documentation and make arms (non-batch scale)
* Develop regiment of standards for collaboration (expanding CONTRIBUTING.md) 
* Working with GOSH
  * Biweekly meetings regarding microscope. Timeline is to be able to expand to other projects by early 2021 (likely near Jan.)
## Long-term timeline
* September-October (2020): Finalize PCB and STL documentation for viable two-motor design
* November-December (2020): Implement Bluetooth module and make appropriate mechanical changes, fixing any additional issues. Reaching out to other organizations to collaborate instead of solely using them as hotspots for design.
* January-April (2021): Beta testing with at least 25 individuals, further 
## QA/QC
* Make tests moving backward, including stress tests on each part. Mechanical to work with manufacturing to accomplish.
* User-centered design
  * Talk with Yitah and create set of failure modes as a whole group
    * (Subteam leads) Convert those to exact QA/QC questions for each subteam
* Current goals before mass production
  * STL documentation
    * Finish guide and size chart and upload to GitHub
  * Finish PCB documentation. One motor is good to go
* Subsequently, create batch documentation

## Updates
* Fundraising- Communication 
  * Building community 
    * (Kiana) Communicate the long term vision out to the world and engage people in the process without overwhelming the decision making of the process... maybe a series of medium posts, or through reddit... dunno your com. channels.
      - Talking to other universities
- Documentation
   - We can put in documentation now!  
      - But first...
         - Which version? 1 motor system - yes it's worth it!
            - Need mechanical and PCB documentation as noted above
         - Who's building it?
            - DIY one person for themselves - that's the MVP
            - Distributed manufacturing partners (DMPs)
         - How many at a time for the DMPs?
            - Distributed manufacturing partners (DMPs)
- Goals
   - What is the actual market size... how many could we get out?
      - 130,000 total in the US, increases throughout the world
      - Short notice, community scale - 50 - 100 kids could be interested
   - 2021 is about beta testing, goal is to make 25 units.  Goals for things to learn are:
      - What are the failure modes?
      - How well does our distributed manufacturing process work... instructions work, are clear, can be achieved?
      - What do they want to do that we didn't provide them?
 - Long term vision
   - Create a community of developers of prosthetics, manufacturers of prosthetics, with those who need prosthetics in a productive way that produces only high quality outputs for those who needs them.

# November 7, 2020 - QA/QC Outline
- Chassis:
  - Part quality
    - Fit together?
    - No print errors
    - Smoothness of surface
    - Does a part need to be sanded?
  - Components fit in corresponding holes and locations
    - Bolts, plugs, electronics
- Electrical:
  - Flex/unflex responsiveness
  - Does LED work
  - Does Potentiometer work
  - Does Bluetooth work
  - Responsiveness voice recognition
  - Voice recognition, flexing (sensors)
    - Run tests on at least 3 individuals
  - How long does the battery last by keeping the system on
  - How clean are the joints
  - Specific QA
    - Soldering inspection and documentation
    - Assembly of parts within the arm, noting which parts used (serial number)
- Mechanical
  - Stress and strain
    - Can arm pick up x weight
    - Can arm withstand x weight
      - Where the weight would be located
    - Grip force
- General
  - Speed test: how fast does it take to go from flex to grasping something
- Standards
  - Mark each person who
    - Printed each piece, and what printer was used
    - Strung the fingers
    - Epoxied the arm
    - Soldered and what they soldered
    - Placed electronic components in the arm
    - Passed each test/trial and the success rate, notes for each
  - Keep track of soldering, printing, and assembly training

- Questions for mentors
  - How should we document QA/QC? Likely SurveyStack
  - What are the standard mechanical tests we ought to conduct on each piece and the arm at large beyond standard compression and grip limits?
  - Should we switch to sockets/JST connections?
  - How should we do weight/stress tests?

# November 21, 2020 - Mechanical Testing
## Overcharging
- Conduct a test that could result in combustion, intentionally overcharging the device with the lid on and determining whether it can contain the blast.
  - If it cannot, install an overcharge protection circuit.
  - Extremely rare, and we make sure to emphasize that the user ought to not use any other charger.

## Wrist improvements
- Insert dowel rod into the wrist, selecting a size that's widely available
  - Might include drillbit in requirements to construct so that it adequately fits in the arm
- Insert metal fastening pins into the knuckles instead of plastic ones.
  - Might also need drillbit, but that depends on the type of pin selected
- Increase wrist diameter
  - Human wrist barely tapers whereas the gauntlet's wrist tapers significantly - unnecessary.
  - Turning mechanism would be identical. Could also potentially increase thickness.
## Expansion
- Reach out to other organizations as equal collaborators since many projects are underway
  - Unify the efforts and learn from their successes and failures as well as having them learn from our own
  - This also allows for more agency.