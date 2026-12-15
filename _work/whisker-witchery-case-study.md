---
title: Using playtesting to shape a stealth puzzle-platformer
summary: Repeated playtests and post-release player feedback helped the Whisker Witchery team refine its direction and respond to players’ interest in speedrunning.
year: 2022–2023
role: UX Researcher
methods: Moderated and unmoderated playtests, Surveys, Thematic analysis, Review analysis
team: 27 students across design, engineering, production, research, and art
timeline: August 2022 – May 2023 (capstone); post-release feedback
order: 4
company: University of Utah
logo: /images/Whisker.webp
---

## The project

Whisker Witchery was my senior capstone project in Entertainment Arts and Engineering at the University of Utah. Over two semesters, a team of 27 students worked together to create a single-player stealth puzzle-platformer from the ground up.

Players take the role of a former witch's apprentice who has been turned into a rat. To transform back, they navigate an oversized world, find ingredients, and use potions while encountering enemies and platforming challenges.

The team needed to understand how players experienced the game as it evolved, identify problems during play, and use feedback to guide design discussions.

- What parts of the game encouraged players to keep playing?
- Where did players encounter difficulties or disengage?
- How could feedback guide changes across builds and after release?
{: .questions}

## My role

As a UX researcher, I supported playtesting throughout the project and shared feedback with the cross-functional team. My work included:

- **Preparing for testing** Played through new builds each week to understand newly added content and changes
- **Moderated playtests** Held live sessions with players every two weeks and recorded sessions with their permission
- **Analysis** Took notes during sessions and thematically coded feedback to identify recurring patterns
- **Surveys** Collected post-play feedback, including after moderated sessions
- **Sharing feedback** Relayed bug reports and themes about game mechanics and engagement to the team
- **Post-release feedback** Reviewed player feedback on Steam to understand what players valued after launch
- **Collaboration and implementation** Worked with teammates across disciplines and implemented some agreed-upon changes in the game engine
{: .cards}

## How we researched the game

### Reviewing each build

I played the game weekly to stay familiar with its current state. This helped me understand new content before conducting sessions and follow how the experience changed over time.

### Testing new versions with players

As the game evolved, we ran live, moderated playtests every two weeks to put new versions in front of players and hear their feedback directly. Sessions with an adjacent student team were held over Zoom, and we used OBS to record with players' permission. These conversations gave the team an opportunity to understand how players experienced the game as it was being developed.

We also gathered feedback through unmoderated playtests. Public access and playtests were promoted through Discord and the game's itch.io page. Internally, team members played the latest build regularly, with playtests tracked in a shared Google Sheet. After playing, participants received a survey link; this included people who took part in moderated sessions.

### Turning playtest notes into themes

During the live sessions, we took notes on the feedback players shared. We thematically analyzed and coded those notes to identify findings that appeared across playtests. Organizing feedback this way helped us see recurring concerns and interests across different sessions and versions, then bring those themes into conversations with the team about the game's direction.

### Looking beyond bugs

Game-breaking bugs were a priority, but we also wanted to understand what made the game engaging. I asked players about moving through the world as a small character, platforming, stealth, potions, and encounters with enemies. I shared both functional issues and feedback about engagement with the team so we could discuss the experience as a whole.

## What players told us

### Some aspects generated more interest than others

During one playtest later in development, 11 playtesters completed a survey about which parts of the game encouraged them to continue playing. Their responses pointed to stronger interest in platforming and navigating a large world as a small character:

- **9 of 11** were very or extremely interested in platforming.
- **7 of 11** were very interested in navigating the large world as a small character.
- **7 of 11** were very or extremely interested in movement.
- **4 of 11** were very interested in stealth. For both magic systems and enemies, **2 of 11** were very interested.

![Survey responses from 11 playtesters across six game aspects. Platforming received nine very or extremely interested ratings; navigating the large world received seven very interested ratings. The chart shows the full distribution for each aspect.]({{ '/images/whisker-player-interest.png' | relative_url }})

*Post-play survey responses from 11 moderated playtesters in one later-stage playtest. Each bar shows the distribution of ratings for one game aspect.*

This is one snapshot from a later stage of development, not a summary of every finding across the project. It illustrates how playtesting and conversations with players gave the team direction about what to reconsider. The survey shows reported interest; it does not establish whether players successfully used a mechanic or whether a subsequent change improved their experience.

### Stealth and enemy encounters were not creating the intended challenge

> Playtest feedback suggested that players were not prioritizing stealth and that enemies were not presenting a significant challenge.
{: .finding}

The team reviewed these observations alongside feedback about the aspects of the game that players found engaging. Together, they raised a design question: if stealth and enemy encounters were not drawing players in, should the team continue to center them or place more emphasis on the parts of the experience players found compelling?

## How research informed the game

The team used playtest feedback to revisit its direction, shifting emphasis toward platforming and world design. Rather than relying on stealth and enemies as the primary source of engagement, the team could focus its design discussions on the experience of navigating and moving through the world. Across the year-long project, player feedback also contributed to discussions about functionality and design iterations.

- **Game direction** Feedback helped the team reconsider the balance between stealth and other elements of the experience
- **Ongoing iteration** Repeated playtests helped the team surface bugs and gameplay concerns as new builds were developed
- **Cross-functional decisions** Player observations were shared with designers, engineers, producers, artists, and other team members
{: .cards}

This example is one part of a broader cycle of research and iteration across the project. The available information does not establish how specific development changes affected player engagement.

## Continuing to learn after release

Our research did not stop when the game was released. The team also looked at direct player reviews on Steam to understand what people valued in the released experience.

### Players wanted to compete on completion time

**What we heard.** Reviews showed that players enjoyed speedrunning and wanted to compete for faster times. This pointed to an opportunity to better support a way of playing that mattered to them.

**What changed.** In response, the team added a time tracker and an in-game leaderboard for completion times. The additions gave players a way to track and compare their runs within the game.

### Listening to critical feedback after launch

Steam reviews also highlighted parts of the experience that needed work. Some players reported performance issues, including lag when many visual effects were on screen, and movement that could feel slippery or glitchy. Although we had tested the game during development, release helped bring the impact of these issues into clearer focus.

<figure style="margin: 1.75rem 0; padding: 1.25rem; background: #eef6f1; border: 1px solid #c8ddd1; border-radius: 14px;">
  <img src="{{ '/images/whisker-steam-performance-review.webp' | relative_url }}" alt="A Steam review describing difficulty running the game and a lack of graphics settings." style="display: block; width: 100%; height: auto; margin: 0; border-radius: 8px;">
  <figcaption style="margin-top: 0.8rem; color: #405d52; font-size: 0.95em;">A player review highlighted performance and graphics-settings concerns after release.</figcaption>
</figure>

The team intended to continue addressing these concerns and released a patch to help with some of the issues. The feedback was a reminder that research continues after launch: reviews can reveal where the released experience falls short and help the team identify areas for further work.

> Player feedback helped guide decisions both during development and after release—from reconsidering the balance of game mechanics to supporting an emerging interest in speedrunning.
{: .finding}

The reviews identified an opportunity and informed changes to the game. The information available here does not establish whether those additions increased engagement or how widely players used them.

## Reflections

### Collaboration made research useful

Working with teammates across disciplines required ongoing communication. Sharing player feedback and building relationships with designers, developers, and other partners helped the team discuss findings and maintain a shared direction.

### Understanding implementation supported collaboration

Working in the game engine and implementing some of the agreed-upon changes helped me better understand how mechanics were built and what it took to put design decisions into practice.

