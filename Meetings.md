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



# September 3, 2020 - QA/QC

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

## Electronics safety
Consider LiFeP: slightly heavier and less energy dense, but far more safe
* Less memory effect in LiFeP
* Protect against overcharging and have protection on the charger and the battery itself; have the chip on our own board to not rely on protection circuitry
  * This allows us to look at the amps themselves; could use Coulomb counter
  * USB-C 5v charging for now, but in future add additional control and move toward 100W charging power

## BlueTooth possibilities

motor speed for bluetooth; research purposes; database of data collected from users - when using, battery levels at time, and how often, an arm counter (people like stats, and it helps for guiding for therapists);

RGB lighting that you could control via BlueTooth

Photoresistors for determining daylight

tony stark circle of white lights to light up if someone comes near them - can basically be a flashlight; work with google or alexa

embed a phone or have a slot for it - non-BlueTooth

arm has phone charger - if we get a USB-C port, we could charge the arm or charge a phone with the arm

Bluetooth - remote software updates, service (esp good for covid) - testing and all that, 

spi port, ws 2812 for rgb lighting - just setting aside the hardware, same for bluetooth


http://www.openscad.org/ - very handy for simple modifications; can import stl files


Potential alternate method for changing modes: orientation switch so that when their arm is down, if they flex, they change modes

Haptic feedback - pressure and temperature along with how hard they're flexing and how much they're putting pressure on something;
* Don't want to over-vibrate to create phantom vibration

make their arm a lightsaber - use phone to make sound

built-in fan

fingertip pen

if bluetooth, make it an hid device so it can be a video game controller so you can keymap