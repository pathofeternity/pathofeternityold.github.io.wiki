# Cultivation incremental:

2 'modes':   They aren't 'choices' like other incrementals, but both are needed to progress.  The idea is the player will be 'active' when they want to, and leave it idling to gain more power when they aren't around  ---no clicking involved because clicking is cancer

---Idle mode = training/meditation

---Active mode = events, exploring, tournaments, etc

Introduce new mechanics often (obsolete old ones that don't matter anymore once they've been maxed out)

## Currencies 

(these will  be created and removed as the game progresses)

**Cultivation**  -- this is the main ‘power’ level of the game, and one that determines your ultimate progress through the game.   It’s roughly equivalent to the amount of qi you possess

**Lifeforce** -- the time limit of the mortal realm.  When your life force runs out, you die and reincarnate.  This is extended by advancing through major realms.  Some techniques can actually expend life force to exhibit extreme offense or defense effects.

	R1  80 years

	R2  150 years

	R3  500 years

	R4  1000 years

	R5  1500 years

**Body**

**Mind**   --- these three describe how strong the 3 parts of your being are.  Different encounters will require different levels of success

**Soul**   --- these three all have ‘bars’ showing your current status.  The bars are full by default, but go down as tasks are performed.  If any of the three bars hits 0, the task fails

**Fire**

**Water**

**Earth**   -- these represent how much of each type of elemental qi you possess.

**Wind**

**Foundation** ---this starts at 100%, and it goes down when you over-consume pills, or as a side effect to some skills/techniques, or by an imperfect breakthrough.  It is a multiplier on everything else, so it’s important to keep it high.  It can be repaired slowly over time or via very rare pills or treasures.

## Idle Mode

This is where you train/cultivate/meditate passively.  My current plan is 1minute = 1year in idle mode.

1 minute = 1 year

5 seconds = 1 month

1 seconds = 1 week (smallest game tick maybe?)

Management of activities?  Specify % of time usage between activities?  Speed/effectiveness is based on active mode actions

**Meditation** --- this simply accumulates qi based on the multipliers gained elsewhere, the main way to improve your bas power

**Physical Training** -- improves your body power, making your bar longer and improving results from physical based techniques

**Elemental Training** -- gather elemental qi which makes elemental skills more powerful.  Effectiveness based on affinity

**Skill Training** -- spend time to focus on one technique and improve its proficiency

**Consolidating Training** -- damage can be done to foundation by over-consuming pills, or by partially failing a breakthrough but ultimately succeeding.  It’s not always possible to completely repair it in all situations, as time is limited in the mortal realm.

### Influences

Many things can alter the rate of idle mode:

**Insights from Battle** -- while meditating on previous fights, your cultivation will increase faster.

**Insights from Technique usage **-- when using techniques, you will get some experience, but you will also get some ‘shadow experience’ which can be contemplated in idle mode to convert into real experience

**Pills** -- pills can have a huge effect on cultivation, from increasing speed to giving instant cultivation boosts.  Using too many will damage the foundation.

**Special Training Facilities** -- sects contain special places which allow for accelerated training.  Disciples may be allotted some time if they are favored, or they may purchase time with currency

## Active Mode

Direct power does not increase during active mode

### Breakthrough

Your cultivation will always be limited at the max of your level and not grow higher.  To allow further progress, you must break through your limits.  This is easy at first, but starts to have requirements on other things like body level or mind level to pass

When ‘breakthrough’ is started, a bar will start to fill, and it will drain the other body/mind/soul meters as it does.  The requirements get stricter as time goes by, and this becomes a sort of persistent goal to meet the next requirements.

‘Programming’ for dealing with the breakthrough?  Use defensive techniques/specify how to handle the breakthrough.   These start with simple meter drains but can get much more complicated later

When you get to rank 10, you must face a ‘tribulation’ which is basically a super breakthrough.  These have much higher requirements and include attacks that you must withstand.  This becomes a battle of sorts, and if you succeed, you advance to the next major realm

### Events

Tournaments

Exploring

Alchemy

Inscription

Weapon forging

Story based events(?)

Tournaments let you show off your awesomeness and get some treasure --- gain 'insights from battle' and 'treasure'

Exploring -- go to dangerous places and look for fortune -- gain 'insights from battle' 'treasure' and 'techniques' and other things

Alchemy -- Make pills -- pills have many effects

Inscription -- Improve weapons, pills, or body itself!

Weapon forging -- Improved success in tournaments and exploring

Insights from battle build up as you fight things and will be depleted during training/meditation to increase the effectiveness of it

Pills can also increase the effectiveness of training, or directly improve your cultivation level at the expense of damaging your foundation (Spend time 'consolidating training' to repair damage)

### Battles

Of course, fighting against arrogant young masters!

Offensive and defensive techniques will be used against each other semi-automatically

Some kind of 'programming' of usage?

Limited slots means you need to pick the right skills to take into battle

Training in many different techniques helps

Elemental affinities/weaknesses will come into play

My wish here is to make a somewhat compelling 'build' type thing, where you need to think/build your character in a certain way to win fights

(my intention is that at the start you need to try and make the best out of your body's strengths, before eventually you can just power through based on sheer innate talent

--if you get a lucky fortune and get an amazing movement technique from an old tomb, you can tailor yourself to take max advantage of it

--this can probably be worked out better)

Not just fighting people, this battle system could be designed to suit many different purposes such as alchemy, weapon refinement, tribulations, and breakthroughs as well by doing the ‘configure your skills’ method

### Exploration

Each travel/obstacle node has a time cost, and a mind/body/spirit cost.

Having an appropriate skill lets you get by at a reduced cost.

E.g. travel to X: 4 weeks and -10 body with no skill, 1 week and no -body with a movement skill.

Irrelevant skills are greyed out. Hovering over a skill changes the cost display to preview the adjusted cost.

Have nodes with multiple ways past them. Nodes should have a flavor blurb suggesting what skills are effective.

### Combat

Each skill has 2 numbers:

Power - represents the overall strength of the attack

HP damage multiplier - represents how good the attack is at actually breaking things

To the player, this gets represented as force and max damage.

Each attack may have tags:

Bypass

Barrier (Frontal or omnidirectional)

Elemental tags

Attack types:

Normal (1x damage multiplier)

Defensive (High power, low multiplier)

Fragile (low power, high multiplier)

Bypass

Barrier

Any attack tagged as a Barrier has a 0x damage multiplier (the two are basically equivalent) and will never do damage.

When two attacks meet, compare their powers. Whichever one has a greater power goes through, with the opposing attack's power subtracted.

E.g. attack with power 20 vs power 10 goes through as a 10 power attack.

All remaining power is multiplied by the multiplier and deals that much damage.

Attacks meeting barriers: Barriers compare their strength to post-multiplier damage. This makes it so that defensive attacks don't become oddly good at barrier breaking, and fragile attacks incidentally are good at it.

### Alchemy

Alchemy uses the same system as battles, but the enemy is 'finishing the pill' instead of a monster

Step 1:  Refining ingredients  --using fire to extract the essence of each material (highly requires flame qi and control)

Step 2:  Pill formation --combining all into a pill (high mind and fire make this easier)

Step 3:  Pill tempering --amplify effects (this can be done multiple times at a higher risk of failure, but each success increases the effects!)

# Realms of Progress

The gameplay and goals change over time.

## Mortal Realm

This features a soft reset/prestige mechanic 'reincarnation' provided by a heaven defying artifact that lets you keep some portion of your training across reincarnations

Gain 'karma' from overall progress when you reincarnate, which can be invested into your innate talent

Body/Mind/Spirit  talent (increases rate of progress)

Elemental affinities (increases rate of progress for these, and requirements for sect choices)

### Sects

One of the defining mechanics of the mortal realm

Many sects exist, but the better ones are choosy about their disciples

Sects may have requirements for innate talent, elemental affinity, or base cultivation level

Once you join a sect, you can train in their 'foundation technique' and gain treasures/pills

Some sects focus on body, mind or soul specifically

Sects have 4 'levels' of access  (You can either rank up over time, or come in with a higher status based on innate talent)

'Outer Disciple'

'Inner Disciple'

'Core Disciple'

'Prime Disciple'

Outer/inner disciples can only train the sect's techniques to a limited level

Core disciples can train in the entire technique

Prime disciples can also train in the succession technique and gain special resources

Examples:

Village Sect (Has 0 requirements)

	Low tier physical techniques

	Few resources (pills, training zones, etc)

Flame Sect (Requires any kind of fire affinity)

	Low tier fire based techniques

	More resources

Heaven's Chosen Sect (Requires all S talent)

	Max tier techniques

	Max resources

	This sect basically preps you for transition out of mortal realm

### Region

Where you reincarnate determines what sects are available to join, what level of encounters/events you may undertake, and what kind of results you can gain

Outinthestix region of Lowclass country

	Village sect and some other super low tier sects

	Low qi concentration, so no multipliers on training

	Opponents are low level, treasures are low level, etc

Capital region of Lowclass country

	Higher level sects, maybe a branch sect of a stronger sect

	Higher qi concentration, multipliers on training (you go faster just because there is more qi to absorb in the air)

	Higher quality opponents

Highclass country

	Main branches of mid tier sects are here

Capital of Highclass country

	Main branches of high tier sects are here

	Extremely dense qi = better training

	Highest quality opponents, treasure, etc

### Techniques

Techniques have a few types:

#### Foundation Techniques

	This is an entire suite of techniques used as the foundation of a sect’s power.

	It can contain:

		Cultivation technique --This is the fundamental technique that determines the basic output of your cultivation

		Offensive techniques --These are used for attacking

		Defensive techniques -- used for defending attacks or hazardous environments

		Movement techniques -- Has a big impact on battle

		Succession technique -- Only taught to the Prime disciple(successor to the sect), has the best effects, can also function as a ‘key’ to some other things

	As you become more familiar with the foundation technique, more of its underlying techniques will become usable

	Generally you can only use the underlying techniques if you are practicing its cultivation method

	This can only be used if you are part of the sect

#### Loose Techniques

	This is just a single technique you can learn that isn't attached to a cultivation method and has no requirements.

	These techniques are taken with you across reincarnations (to use them has certain requirements)  So eventually you’ll have a wide range of skills to choose from

#### Ancient Heritage Technique

This is similar to a foundation technique in that it contains a series of techniques inside itself.  These are found only as lucky fortunes during exploration.

Generally they are a series of successively more powerful techniques.  They can only be used in sequence, and it requires much training to unlock the later parts.

Ex.   ‘Triple Slash’ technique is made of three techniques in a chain ‘First Slash’ ‘Second Slash’ ‘Third Slash’.   The power and cost of each doubles each time, so as long as the user can withstand the costs, they can exhibit massive power.

#### Derivative Techniques

If you learn the technique a technique is derived from, it will naturally evolve and add part of its training into the new technique.

	Ex.  Lesser Fist of Flame will automatically transfer some portion of its training and disappear when you learn Fist of Flame

#### Technique Slots

While you can learn any number of techniques, you can only use/practice a certain number at once (more slots can be opened up later?):

	One cultivation technique

	4 offensive

	2 defensive

	1 movement

### Karma

Karma is the 'prestige currency' of the mortal realm.  Karma is built up based on overall cultivation level and can be used to improve your next reincarnation's innate talent.  Eventually you can max out every stat and be a godlike talent (this is actually required to advance past the mortal realm and is the 'goal' of the realm)

#### Body/Mind/Spirit

F = 0

E = 10

D = 20

C = 40

B = 80

A = 160

S = 320 points of karma

Higher ranks = direct % bonuses to training of that field

#### Elemental

Elemental affinities are generated randomly per reincarnation.   At least F rank affinity is needed to practice or use a skill with an element

Affinities are generated using 'blocks' of various sizes:   1,3,5,7 points

Blocks are randomly attached to 1 of 4 elements (eventually you can buy enough blocks to guarantee S rank on all 4)

Starting out only 1 element is chosen, but dual/triple/quad can be unlocked with karma

F = 0

E = 10

D = 20

C = 40

B = 80

A = 160

S = 320 points of affinity

### Karmic Memories

Aside from karma, you also gain karmic memories, which is attached to every technique separately.  Training in a technique lets you relearn it later at a faster rate.

### Elemental Essence

These are treasures that can be found in explorations or from enemy monsters or other events.  They are a condensed almost sentient being of an element that will advance your power with that element.  They must be 'tamed' to become a bonus though, and taming them can be extremely difficult.  Have many grades as well.

### Concepts

Also, as you train in elemental techniques, you gain insight into the 'concept' of the element, which confers a bonus to training related to that element. A certain level of concept is required to understand the higher stages of elemental techniques.

### Major/Minor realms

Inside the mortal realm are multiple major and minor realms -- there are 5 major realms, and 10 minor levels of each

Each major realm should introduce some kind of major feature to focus on for the entire major realm

Essence	1-5	body/mind/soul training

6-10	mind/battle insight

Foundation	1-5	elemental affinities

6-10	alchemy

Azoth		1-5	elemental essence

		6-10	soul

Nascent Soul 	1-5	concepts

		6-10	ancient heritage techniques

Demigod 	1-5	energy conversion

		6-10	

### Time Limit/Aging

As a mortal, you age and die like a mortal.  This is basically a limit on run length, and this goes up as you progress through the major realms of the mortal realm.

When you run out of time, you are forced to reincarnate and cash in your karma

### Energy Conversion

The final hurdle to advance past the mortal realm is converting all of your energy into immortal energy.   This is a hard and long process though.  The first time you make it to demigod 10 you'll find that the conversion process will take thousands of years and you just dont have that much time.  By practicing the conversion and growing stronger via other methods you can cut down the time it takes to complete until it is doable in your lifespan.

## Immortal Realm

This is super preliminary and just a few ideas

No soft-resetting -- now that you're immortal, you don't need to reincarnate anymore.

The main progress in the immortal realm is **Bloodline.**  You will slowly change and improve your human bloodline by gaining the heritages of various divine beasts.

Techniques still exist, but mortal techniques are useless.  You gain new techniques based on bloodlines you've obtained

### Bloodlines

Diety Tier:

Black Tortoise

Jade Dragon

Red Crane

White Tiger

Lesser tiers:

Gain each bloodline 'drops' at a time.  More drops = stronger bloodline = more techniques

Rebirth:   Can burn away all existing blood to regenerate it with higher purity

### Laws

Similar to concepts, laws give you insight into the core relationships of the energies of the universe.  Attaching the ‘Law of Fire’ can turn a simple fireball into a massive conflagration. 

### Natal Weapon

This weapon is fused with your soul and is a part of you.  It grows stronger as you do and is a large part of your strength

