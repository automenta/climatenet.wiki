# HOW TO AUTOMATE PLANET EARTH
computer and internet technology has, for some time already, reached a level of power that suggests ways we can radically change how we perceive and edit our realities.  would you like to optimize measurable qualities of your and other beings' existences?

![](https://raw.githubusercontent.com/automenta/climatenet/master/src/web/netention/icon/unknown.png)


## Climate Measurement
fact, measurable observations, sensor networks


## Climate Editing 
describing idealized or alternate realities for discovering actionable plans to realize them, starting from current conditions


## Predicting Intention and Discovering Where It Inter-Personally Intersects
![](https://raw.githubusercontent.com/automenta/climatenet/master/src/web/netention/icon/need.png)

Computer activity logging software like GNOME Zeitgeist gathers data in different application contexts, like opening a file or visiting a webpage, etc.  The collected data is stored in a database for the user to browse, search, or some other purpose.

    http://en.wikipedia.org/wiki/Zeitgeist_(free_software)
    https://wiki.gnome.org/action/show/Projects/Zeitgeist?action=show&redirect=Zeitgeist
    http://www.omgubuntu.co.uk/2012/08/is-zeitgeist-spying-on-you
    https://answers.launchpad.net/zeitgeist/+question/260500
    http://en.wikipedia.org/wiki/GNOME_Activity_Journal

This event stream (generated while the user operates the computer, and any other expressible activity can be included like GPS location, etc..) can be combined with a small mostly unobtrusive application designed to run in a desktop system tray, or as a service in a mobile OS.

This application, with a simple GUI that fits in the dimensions of a small popup window, does a few basic things:

    Apply learning algorithms on the collected activity stream to build a model that can predict user "intent"
    Notify the user of the current inferred "intent" and when this changes.  This gives the user an opportunity to correct it
    In the case a user wishes to describe his/her current "intent", a small text edit in a simple UI form can be completed, adding the observation into the activity stream among other data being collected.  These entries are supervised feedback and the most valuable data for the model to consider.
    In the case the prediction is incorrect, but the user does not want to describe the actual intent, clicking an 'X' button can be used to easily train the system with some unlabeled negative feedback.
    In the case the prediction is accurate, a checkbox button can be clicked to provide generic unlabeled positive feedback.
    Toggle for "incognito" mode in which activity recording is suspended

At any given time, a computer user can conceivably give an answer to the question "what are you doing?" or "why are you doing what you're doing?"  Even if the user can not or refuses to answer, enough contextual data in the activity log can be used to identify and classify intention / behavior patterns.  A blank intention can be created when an anomalous context first occurrs, and a user can label it immediately or at some point in the future.

These additional annotations within the user's activity stream provide not only additional important and discerning semantic metadata, but can form model of intentionality that should be able to implement the essential matching features of Matt's Mailpool.  The difference is that instead of writing e-mail messages to nobody in particular, messages consist of an activity stream (or more compactly: the rules and parameters of the locally learned models, which are a lossy compressed representation of one's computer activity patterns and the intentions which motivate them) are automatically shared in the network "pool".

For learning the activity -> intention models, something like these ML tools might work:

    Loom is a streaming inference and query engine for the Cross-Categorization. Loom learns models of sparse heterogeneous tabular data, with hundreds of features and millions of rows.
        https://github.com/priorknowledge/loom 
    GRMM is a toolkit for performing inference and learning in graphical models of arbitrary structure. Its main features are: GRMM supports arbitrary factor graphs, which subsume both Markov random fields and Bayesian networks. It includes efficient implementations of several inference algorithms, including junction tree, belief propagation, and Gibbs sampling. All inference algorithms work for factors of any size (not just pairwise).  Ability to train conditional random fields of arbitrary structure and parameter tying. GRMM can handle continuous features, but only discrete variables.
        http://mallet.cs.umass.edu/grmm/general_crfs.php
    Autoweka http://www.cs.ubc.ca/labs/beta/Projects/autoweka/

Many "threads" of intentionality are assumed to be running in the human mind, which began some time in the past, with usually one primarily active in any given moment.  Thus the model predicts not just one intention but a prioritized distribution of intentions that persist through time, an analogue of a CPU task manager for the human mind.  When the system is confident about its knowledge of the user's current intentions, then a comparison or matching can be applied to other users intentions. 

The labels entered by a user are not necessarily as important as the evidential details linked to an intention's associated context.  It's obvious that the same activity can be described in zero or more of many different ways depending on one's attitude.  I might describe this activity as "share an idea about mailpool" and maybe a moment later feel the need to clarify by adding "automate planet earth".  You may find it helpful to categorize your act of replying as "pretend like i understand what this means" or "discourage a stupid idea" and they will have to share some context (ex: text keywords of the messages) as a basis for an association.  the learned model can make use of a short-term history / sliding window of recent events to add additional evidence for or against one conclusion or another.

I suggested something like this before in the form of a web proxy server that intercept's a user's web browser activity.  That is another option for generating a fraction of Zeitgeist's activity stream, and can be used when a desktop application like Zeitgeist is not available.  Online ad networks have always collected such data about remote users, basically with the same goal: to know what motivates a visitor in order to be able to form more enticing solicitations.  This inverts that parasitic model and allows users to know when a substantial amount of evidence suggests which of their intentions intersect with whom.

in an advanced use case, a user can use labeled intention events as references for expressing other logical relations between them, for example, to explicitly point out that two events are co-occurrent or not (ex: conjunction, disjunction operator) or that one follows another (sequence/parallel operators), similarity, negation, inheritance, etc... these would form a basis for autonomous modes in which the computer can achieve the user's intentions automatically (ex: invoking a series of commands when it is certain they will achieve that which it is certain that the user intends).

## everything observable is already an advertisement
of course this connects with Dr. Eliza in several ways.  both intents to solve a problem or find/allow someone to solve it for you would be recognizable. and if a user is aware enough to realize a problem exists, and want to describe it, a special problem form would be 1-click away from popping up, ready to capture it.

all the online services collect more data about their users than they share with their users (if any).  they then try to use this to sell them something (or worse).  in my experience, google's ad network does a terrible job of this - with the amount of data they have on me they could be finding much better ads. maybe they know i am not likely to ever buy anything (as my purchase history must indicate) so they process my profile in some low priority pool that ends up only generating shit ads that just waste my time.  but that is the issue here - people with cash (or predicted to have cash) will get preferential treatment one way or another when a centralized profit-driven entity is involved.  the obvious SOLUTION to this PROBLEM is to end the whole monetized advertisements scam by showing how it amounts to nothing more than a bad joke

![](https://raw.githubusercontent.com/automenta/climatenet/master/src/web/netention/icon/can.png)