# Personas
**Persona 1: Dog Owner - Emily**
* Age: 28
* Occupation: Marketing Executive
* Dog: Golden Retriever named Bella
* Needs: Regular exercise for Bella during workdays
* Pain Points: Limited time due to work, reliability of walker
* Tech-Savvy: Yes

**Persona 2: Dog Walker - Jack**
* Age: 22
* Occupation: Part-time Student
* No Pets
* Needs: Flexible part-time income
* Pain Points: Finding consistent gigs, safety
* Tech-Savvy: Moderate

# User Stories
## Emily's User Stories
* As Emily, I want to easily book a dog walk to ensure Bella gets exercise while I'm at work.
* As Emily, I want to track Bella's walk in real-time for her safety.
* As Emily, I want to review the walker to inform other owners about service quality.
* As Emily, I want to view walker ratings to choose the best walker for Bella.

## Jack's User Stories
* As Jack, I want to update my availability to get jobs that fit my schedule.
* As Jack, I want to accept or decline walks to control my workload.
* As Jack, I want a messaging feature to clarify any special requests with owners.
* As Jack, I want to be notified of new walk requests to promptly respond.

# Scenarios

## Scheduling a Walk (Emily)
In this scenario, Emily is currently at her office desk during her lunch break. She is aware that she has a hectic schedule for the next day and won't have time to walk Bella, her Golden Retriever. Emily feels anxious about Bella missing her daily exercise. She logs into the WalkPaw app with the specific intention of finding a reliable walker who can take Bella out the next day. Her goal is to ensure that Bella gets the exercise she needs and is safe during the process. She navigates to the "Find a Walker" page and uses the rating filter, expecting to find a walker who is both available and highly rated. After finding and selecting a walker who meets her criteria, she schedules a 30-minute walk for Bella set for tomorrow. Upon receiving a confirmation notification, she feels a sense of relief knowing that Bella's needs will be taken care of.

## Accepting a Walk (Jack)
Jack is currently in his university library, studying for an upcoming exam. He's feeling a bit stressed about his finances and is actively looking for additional part-time work to supplement his income. His phone buzzes with a new walk request notification from the WalkPaw app. Intrigued and hopeful, he checks the walk details, considering factors like the distance to the dog owner's house and the proposed time of the walk. Jack's goal is to find a walking gig that aligns with his academic schedule, and he expects the app to provide him with reliable opportunities. He decides that the walk fits well into his availability for the next day and clicks 'Accept.' The walk is immediately added to his in-app schedule. Upon receiving the confirmation notification, he feels a sense of accomplishment and financial relief, confident that he has successfully managed to find a job that aligns with his current life situation.

## Scheduling a Walk (Emily) - No Suitable Walker

In this scenario, Emily is at home after a long day at work. She’s worried because her next few days are packed with meetings, leaving no time to walk Bella. Logging into WalkPaw, her primary goal is to secure a well-rated walker for the following day. She goes to the "Find a Walker" page, filters by ratings, but finds that none of the available walkers have good reviews. Her expectation of quality service is not met, so she decides not to proceed with booking a walk. Feeling disappointed and still concerned for Bella's well-being, she logs off the app, contemplating other options.

## Accepting a Walk (Jack) - Timing Conflict

Jack is between classes, casually checking his phone, when he gets a new walk request notification from WalkPaw. Interested but cautious, he checks the walk details immediately. His goal is to fit dog walking jobs around his university timetable, and he expects most jobs to be flexible. Upon reviewing the request, he finds that the proposed time for the walk conflicts with an important lecture he can't miss. Unable to accommodate the requested time, he clicks 'Decline.' Jack feels a mix of disappointment and relief—disappointed because he misses out on a gig, but relieved that he didn’t have to compromise his academic commitments.

## In-app Messaging (Emily and Jack) - Clarifying Special Requests

Emily is at her office, contemplating the scheduled walk for Bella tomorrow. She remembers that Bella has been limping slightly and wants to inform the walker. Logging into WalkPaw, she navigates to the messaging feature, expecting a secure and straightforward way to communicate. She sends a message to Jack, the walker she booked, explaining Bella's condition and asking him to keep the walk light. Jack, studying at the library, receives the message notification. He reads Emily's message and replies, assuring her he'll take it easy with Bella. Both Emily and Jack feel satisfied, knowing they've clarified an important detail.

## Profile Customization (Emily) - Adding Dog's Details

Emily wants to make Bella’s profile as informative as possible for walkers. She logs into WalkPaw and goes to the 'Dog Profile Management' section. Her goal is to provide essential information that can make the walks smoother, like Bella's breed and any allergic reactions. She updates Bella's profile with these details and even uploads a cute picture. Feeling content, she believes that this enriched profile will better guide the walkers.

## Profile Customization (Jack) - Updating Availability

Jack has just received his schedule for the next semester and wants to update his availability on WalkPaw. He logs into his profile, navigates to 'Walker Profile Management,' and updates his available timeslots. His main goal is to only receive walk requests that fit his academic schedule. He feels a sense of control over his part-time job and studies.

## Walk End and Reviews (Emily and Jack) - Rating the Experience

After the walk, Emily receives a notification that Jack has marked it as completed, and get Bella back. She opens the app, relieved that Bella got her exercise, and now wants to rate Jack’s service. She goes to the 'Ratings and Reviews' section and gives Jack a 5-star rating with a comment praising his attentiveness to Bella’s special needs. Jack receives a notification of the review and feels gratified, knowing his efforts were recognized. Both parties feel a sense of closure to that specific transaction and are likely to engage in future walks.

#BDD

### Feature: Scheduling a Walk

#### Scenario: Successful Walk Scheduling by Emily
- Given Emily is logged into the WalkPaw app
- And on the "Find a Walker" page
- When she filters walkers by rating
- And selects a walker who is available tomorrow
- And schedules a 30-minute walk
- Then she should receive a confirmation notification
- And feel relieved

#### Scenario: No Suitable Walker Found by Emily
- Given Emily is logged into the WalkPaw app
- And on the "Find a Walker" page
- When she filters walkers by rating
- And finds no suitable walkers
- Then she should feel disappointed
- And contemplate other options

### Feature: Accepting a Walk

#### Scenario: Jack Accepts a Walk Successfully
- Given Jack receives a walk request notification
- And checks the walk details
- When he finds the walk fits his schedule
- And clicks 'Accept'
- Then he should feel financially relieved

#### Scenario: Jack Declines Walk Due to Timing Conflict
- Given Jack receives a walk request notification
- And checks the walk details
- When he finds the walk conflicts with his lecture
- And clicks 'Decline'
- Then he should feel disappointed yet relieved

### Feature: In-app Messaging

#### Scenario: Emily and Jack Clarify Special Requests
- Given Emily and Jack have a scheduled walk
- And are using WalkPaw's messaging feature
- When Emily sends a message about Bella's limping
- And Jack replies assuring a light walk
- Then both should feel satisfied

### Feature: Profile Customization

#### Scenario: Emily Adds Details to Dog’s Profile
- Given Emily is on 'Dog Profile Management' page
- When she adds Bella's breed and allergic reactions
- And uploads a picture
- Then she should feel content

#### Scenario: Jack Updates His Availability
- Given Jack is on 'Walker Profile Management' page
- When he updates his available timeslots
- Then he should feel in control

### Feature: Walk End and Reviews

#### Scenario: Rating the Experience by Emily and Jack
- Given the walk is marked as completed
- And Emily and Jack are on 'Ratings and Reviews' page
- When Emily rates Jack with 5 stars
- And adds a positive comment
- And Jack receives the review notification
- Then both should feel a sense of closure