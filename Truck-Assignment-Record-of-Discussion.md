## Introduction

SWIM has had a long standing issue of with assigning trucks, this is more fully described at the bottom of this page.  The description at the bottom of the page is a question that was posted to the [TMIP](https://tmip.org/) (Travel Model Improvement Portal) at the end of 2020 / beginning of 2021.  The question posted to TMIP (copied at the bottom of this page) generated a lot of expert feedback from across the industry and across the world.  This page summarizes that feedback in an attempt to capture and record as much of that feedback and expertise as possible.  The summarization of responses is broken into Themes and Specific Guidance.  The **Themes** section captures conceptual approaches and ideas that usually came from multiple sources.  The **Specific Guidance** section covers ideas that were closer to a prescriptive approach for Oregon to consider (as opposed to just a concept to consider).

## Themes

The following bullets are summaries of the main concepts that were shared from the TMIP community on how to better approach Truck Assignment. 

  - Acquiring additional data (example GPS vehicle traces) and re-estimating assignment to better account for penalties.

## Specific Guidance

The following topics and subsections are specific ideas from the TMIP community that Oregon should consider as they think about new ways to approach Truck assignment (and assignment overall).

## Original Question to TMIP Community

Written by Alex Bettinardi 12/31/2020, Accepted/Posted to TMIP 1/2/2021

I have a transportation assignment question for the wild world as 2020 comes to a close.

I'm wondering what ideas / treatments have been applied to try and keep trucks on major freight corridors as opposed to picking an optimal path by simply time, distance, and cost.

As background, this is for Oregon's Statewide model, where we assign freight and passenger traffic separately.  Over the years we have tested various weights of distance versus time, but neither really solves the issue.  In either case (distance priority or time priority) there can be odd network configurations where a shorter time or distance path is through a neighborhood versus on the freeway.  So if we shift the priority some sections look better as far as attracting the right amount of freight traffic and some sections look worse.  Shift it again, and different areas look better and different areas look worse.  To be clear, we block links where trucks are not allowed to travel (and this helps), but there are many links where trucks can travel to reach their shipping destination but they are not primary routes, they are just side routes to finalize the last mile of delivery.  But assignment doesn't know that and uses them at the first instance of those routes becoming optimal.

We recently had a peer state give us an interesting idea - pre-load the assignment with trucks first, so that trucks make a longer trip length decision without knowledge or the easy ability to shift based on local congestion changes.  This idea was very interesting, but after looking at it more, it seems like that would be problematic for analysis in Oregon.  Specifically as Oregon continues to move forward with tolling analysis.  If trucks see a congestion free network first, they would be the first to jump ship at a policy made bottleneck like a toll.  So where some might expect trucks to be the last vehicles to try and avoid the toll; if they are assigned first, they would likely be the first (most likely) vehicles to re-route around the toll.

My current plan/thought is to tag links with national freight highway designation.  Any link tagged as a freight route would see the normal link impedance in assignment (1x).  All links not tagged as a freight route would have impedance multiplied up by something like 2x (would need to play with the multiplier).  This would allow trucks to dodge tolls on other major freight routes, but it would put a high penalty on dodging a toll through a small commercial street.  It would also push the trucks to get on freight corridors as fast as possible and stay there for as long as possible - which I believe would be pretty close to reality.
  
A long question for the end of a long year.  Please share your experience and thoughts with me.  Many thanks

Alex Bettinardi
