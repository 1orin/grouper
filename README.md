# Supa Grupa

_Supa Grupa_ makes rotating discussion groups for a class. Give it a list of students, how many groups you want and
how many rounds, and it gives you a set of groupings in which students meet as many different classmates as possible
and, wherever it can be avoided, never sit with the same person twice.

It is a classroom version of Brad Buchanan's
[Good-Enough Golfers](https://github.com/islemaster/good-enough-golfers), and keeps its solver. The original was built
for a professor who wanted to rotate 28 students through groups of 4 every 15 minutes without repeats; this version
picks up from there and adds the things that go wrong in a real lesson.

## The problem it solves

Putting `g × p` people into `g` groups of size `p` for `w` rounds so that no two people meet more than once is a known
puzzle in combinatorics: the [Social Golfer Problem](http://mathworld.wolfram.com/SocialGolferProblem.html), and its
older cousin [Kirkman's Schoolgirl Problem](http://mathworld.wolfram.com/KirkmansSchoolgirlProblem.html). Perfect
solutions exist only for some class sizes and can take a very long time to find. Good-Enough Golfers uses a genetic
algorithm instead: it finds a very good answer in seconds, and when a perfect answer is impossible it spreads the
unavoidable repeats evenly, so no one pair ends up together again and again.

That trade is the right one for teaching. A teacher needs groups now, for the class in front of them, not a proof.

## What this version adds

### Absences, handled mid-lesson

Students are absent, arrive late or leave early, and a schedule made before class stops fitting. Don't delete an
absent student's name. Instead, click **Mark absent** on a round and click their name:

- They are marked absent for that round and every round after it.
- That round is rebalanced with as few moves as possible, so most students stay where they were told to go. Students
  who were moved are marked.
- Clicking **Done** (or **Regroup later rounds**) re-plans the remaining rounds based on who _actually_ met whom, not
  on the original plan.

If there are more students than places, students take turns sitting out, and whoever has sat out most plays first.

### Seeing where repeats happen

A ⚠ next to a name means that student is grouped with someone they have already been with, or with someone you asked
to keep apart. Hover over it to see who. Repeats are often unavoidable (small classes, many rounds); the mark lets you
decide whether a particular one matters.

### Keeping students apart

- **Never allow these pairs**: students who should not be grouped together, such as two students who need to be
  separated or two who always work together anyway. The solver breaks this only if there is no other way.
- **These students share the same content**: tick this when the students in a "never allow" group are presenting the
  same thing (the same article, the same topic, the same jigsaw piece). After a round, anyone who heard one of them is
  steered away from the others, so nobody hears the same content twice.
- **Prefer splitting these groups**: a softer version, for preferences rather than rules. Listing all students of one
  gender in a line here, for example, encourages mixed groups.

### Group leaders

With **Use group leaders?** ticked, the first _N_ names on the list (one per group) stay with their own group every
round. Useful for presenters at fixed stations, or for TAs and peer mentors who stay put while everyone else rotates.

### Made for the front of the room

- **Fullscreen**: click a round to show it on the projector. Names are sized to be as large as the screen allows.
- **Live name edits**: fixing the spelling of a name updates the groups straight away, without re-solving.
- **Download CSV**: one row per student and one column per round, so each student's sequence of groups is easy to read
  or print.
- **Saved between visits**: your class list, settings and the last set of groups stay in the browser for next time.
- **Dark mode** and a print layout.

## Privacy

Everything runs in your browser. Student names are never sent to a server; nothing leaves your computer except the CSV
you choose to download.

## Run it locally

Prerequisites: [Node.js and npm](https://www.npmjs.com/)

```sh
git clone https://github.com/1orin/grouper.git
cd grouper
npm install
npm start
```

Then open `http://127.0.0.1:8080/` in your browser. There is no build step: the page is plain HTML, CSS and JavaScript.

## How the solver scores groupings

For every pair of students, the solver keeps count of how many times they have been grouped together. When it
evaluates a candidate round, each pair costs the _square_ of that count: a pair that has met once costs 1, twice costs
4, three times costs 9. A round's score is the sum over every pair in every group. Because the cost grows quickly, the
solver prefers many pairs meeting twice over one pair meeting four times, which is what keeps repeats fair when they
can't be avoided.

Constraints feed into the same counts:

| Setting | Effect on the count for each pair |
| --- | --- |
| Never allow these pairs | starts at 10,000 (finite, so breaking it twice is still worse than once) |
| Prefer splitting these groups | starts at 1, as if they had already met once |
| Same content | after each round, +2 between a student and everyone who heard the same content |
| Earlier rounds and absences | rounds already shown are kept as they happened and only add to the counts |

The **conflict score** shown on each round is this internal number. For small values it is roughly the number of
pairs that have met before; lower is better and 0 is perfect.

## Credits

The solver and original application are
[Good-Enough Golfers](https://github.com/islemaster/good-enough-golfers) by Brad Buchanan (2017), MIT licensed.
For a more rigorous approach to balanced breakout groups, see Alice Miller's work at the University of Glasgow,
[Breakout Group Allocation Schedules and Social Golfer Problem with Adjacent Group Sizes](https://www.mdpi.com/2073-8994/13/1/13)
(2020).

The favicon is a modification of golf.svg from https://www.mapbox.com/maki-icons/, licensed CC0.
