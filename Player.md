<link href="resources/style.css" rel="stylesheet" type="text/css" />

# Jumping/Flying
<canvas class="jump"></canvas>

While on the ground, press the [jump button][1] to [jump][2]

<canvas class="take-flight"></canvas>

If the [jump button][1] is pressed while in the air, the player performs a midair jump
- Expends one [flight point][3]
- Activates [flight mode][4], if not already active

<canvas class="hover"></canvas>

While in [flight mode][4], the player falls slowly
- Slowly reduces [flight points][3]
- If all [flight points][3] are reduced, [flight mode][4] deactivates and the player plummets like a rock

# Dash

<canvas class="dash"></canvas>

The player's signature move is the [dash][5]
- Hold down the [dash button][6] to send out the [reticle][7] (represented here by a blue arrow) 
- The [reticle][7] starts at the player's position and moves outward along the player's [aim direction][8] while the [dash button][6] is held
- When the [dash button][6] is released, the player performs a [dash][5] by quickly moving over to the [reticle][7]'s last position

[1]: Glossary#jumpButton
[2]: Glossary#jump
[3]: Glossary#flightPoints
[4]: Glossary#flightMode
[5]: Glossary#dash
[6]: Glossary#dashButton
[7]: Glossary#reticle
[8]: Glossary#aimDirection
