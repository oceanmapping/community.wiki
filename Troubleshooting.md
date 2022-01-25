Solutions for common issues in data acquisition or processing.

These topics have been pulled from a wide variety of other media (email, Slack, bug tracking spreadsheets).  Credit for an original source is given where it is known, though there are almost always many contributors to the process.

All issues are welcome to raise awareness, identify trends, and hopefully improve outcomes.

Solutions proposed here:
1. are to be used as a guide at the operator's own risk
1. may work only for particular configurations, or not at all
1. do not replace (but should highlight) guidance provided by manufacturers

# Discussions and Solutions
For the purposes of this wiki, resolving a **new troubleshooting topic** is broken into two steps:
1. Step 1: [Discussing the topic](https://github.com/oceanmapping/community/discussions/categories/troubleshooting) until a solution is identified
    1. This makes it clear that a troubleshooting topic is active and invites input from experts, manufacturers, etc.
    1. Even if you have a solution, please post it as a Discussion first for feedback
    1. Please follow the [GitHub Community Guidelines](https://docs.github.com/en/github/site-policy/github-community-guidelines)

1. Step 2: [Adding a solution](#adding-solutions) to this page once an answer is generally agreed upon
    1. The symptom and solution are condensed for easy reference; no need to read through the whole discussion again!
    1. The Discussion is updated with a link to the solution page or closed altogether 

(NOTE: It's possible this approach will be augmented or replaced with the GitHub Issues feature, pending further discussion.)

# Adding solutions
Once a solution has been identified in the Discussion, it is important to condense and clarify the topic's symptoms and solution for quick and easy reference.

1. Add a brief but descriptive topic (at the ### level) under the appropriate Troubleshooting section
1. Clearly and concisely describe the symptoms, solution, and limitations (with images where helpful)
1. Add a link to the original Discussion for readers who want more context
1. On the original Discussion, post a link to the solution

# Kongsberg
EM and SIS topics

## EM hardware
### Missing RX sectors / RX card reseating

## SIS software
### Gridding engine crashes

## Swath artifacts
### Railroad tracks / Erik's horns
Context: EM deepwater system (e.g., 12-100 kHz) operating over acoustically 'soft' sediments
Symptoms: A bottom detection artifact near nadir known as 'railroad tracks' (or, affectionately, ‘Erik’s Horns’) based on its appearance in the grid.  Examples below from are from EX2101 with an EM304 MKII / SIS v5.6.0.441.

![Swath artifacts near nadir showing up as 'railroad tracks' in the grid](https://github.com/oceanmapping/community/blob/main/wiki%20troubleshooting%20eriks%20horns.png)

The system appears to be detecting high-amplitude returns from the specular reflection (i.e., near-nadir seafloor that is directly facing the echosounder) and tracking this return on RX sidelobes at a fairly constant range out to several degrees on port and starboard. 

Solutions: Two steps have been helpful in reducing this artifact: reducing the Penetration Filter strength and changing the TX Tilt angle.

1. The Penetration Filter may compound this artifact by encouraging the bottom detection process to select shallower candidates for each RX beam near nadir, such that the reported bottom detections follow the constant-range trend as it moves above the seabed out to several degrees on each side.  Reduce the strength of this filter to WEAK or Off.

2. Another method of reducing this artifact is to slightly reduce the nadir reflection strength by tilting the TX direction forward or aft by up to a few degrees.  The highest-amplitude return is directed slightly away from the sonar, allowing the bottom detection process to more clearly distinguish between the seafloor (at the correct range for each RX beam main lobe) and the high amplitude of the first return (at a constant range across many RX beam sidelobes near nadir).

Subsets below show the artifact (top) with normal runtime parameters (top) and after tilt and filter adjustments (bottom).

![Differences in 'railroad tracks' artifact near nadir with changes to runtime parameters](https://github.com/oceanmapping/community/blob/main/wiki%20troubleshooting%20eriks%20horns%203.png)

Notes:
1. Adjusting TX Tilt is especially helpful when the Penetration Filter strength cannot be reduced, either because it already OFF or reducing the strength leads to excessive 'punch-through' at nadir.
1. The TX tilt needs adjustment based on local slopes to make sure the transmission is a few degrees off from orthogonal (i.e., so the specular reflection is not directed exactly back to the sonar).  Make sure to apply TX tilt adjustments in very small steps, such as the TX beamwidth of 0.5 deg, to avoid leaving gaps.
1. Recent versions of SIS 5 support an iterative fore-and-aft transmission tilt feature effectively implementing this solution while maintaining uniform alongtrack sounding density.  This feature reduces the risks of excessively 'punching-through' at nadir when tilting into a slope and leaving gaps when manual tilt adjustments are made.






