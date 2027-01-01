---
title: "Mosslight: Nightshade"
subtitle: A shapeshifting roguelite metroidvania where a change of perspective opens a path.
summary: A procedural, perspective-shifting adventure available in the browser and as a public iPhone and iPad beta.
date: "2026"
featured: true
weight: -3
tags: [Game, Procedural generation, Roguelite]
image:
  wide: true
  banner: true
  alt: The Mosslight logo beside a green slime perched above a luminous cavern waterfall.
links:
  - name: Play Mosslight in your browser
    url: https://venetanji.github.io/mosslight/
    homepageLabel: Play in browser
  - name: Join the iPhone and iPad beta on TestFlight
    url: https://testflight.apple.com/join/8D3zW3jh
    homepageLabel: TestFlight beta
  - name: Explore the source on GitHub
    url: https://github.com/venetanji/mosslight
---

You wake up as a slime with six hearts and a whip. A defeated creature
might leave you a wing, a horn or a spore. Fuse the parts into a weapon,
then face the guardian who can give you a new body.

## One cave, two ways through

I wanted switching perspective to solve a problem the player could see.
In profile, a shaft invites you to jump between its walls. Touch a violet
shrine and the room opens out overhead. Now you can weave between hazards
to reach the other side.

![Side and overhead views of the same cave seed, with platforms, a guardian and a narrow passage between spikes.](../../assets/projects/details/mosslight-views.webp)

I use a shared seed to generate both views. The paths can change between
runs, but a shrine has to make sense on both sides of the switch. Enemies
keep their combat state through the transition, so a change of view
won't get you out of a fight.

The browser version is playable now, and the iPhone and iPad edition is
available as a public TestFlight beta. Stand by a violet crystal in the
browser and press **Enter** to shift. The beta is a preview release, not
an App Store launch.
