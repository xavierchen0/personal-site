+++
date = '2026-12-02T19:25:16+08:00'
draft = false
title = 'Permutations and Combinations Are Not Scary'
math = true
+++

Oooo scary formula alert!

<strong id="permutations-formula">Permutations Formula</strong>

{{< math >}}

{}^nP_r = \frac{n!}{(n-r)!}

{{< /math >}}

<strong id="combinations-formula">Combinations Formula</strong>

{{< math >}}

{}^nC_r = \frac{n!}{r!(n-r)!}

{{< /math >}}

where $n$ and $r$ is the total number of distinct objects available and the
number of objects being selected from those $n$ objects respectively, and
$0 \leq r \leq n$.

When asked to find the number of permutations or combinations of something, many
of my peers, myself included, would freeze up and be like "Wait! Let me find the
formula!" before we are able to start computing it. But it doesn't have to be
this way ...

Let me attempt to convince you that you don't need to memorise the formula as
just by understanding the intuition behind it, you can arrive at the formula
yourself!

---

The number of permutations is just the number of ways you can arrange items
where the order of items matters. Let's start with an example to understand what
that means.

We have four distinct
[ducks](<https://en.wikipedia.org/wiki/Duck_family_(Disney)#Family_tree_by_Don_Rosa>):
Donald, Huey, Dewey and Louie.

![Donald in a sailor hat, Huey in red, Dewey in blue, and Louie in green.](/images/writings/four-ducks.svg)

Now, what if I asked you how many different ways you could arrange the four
ducks in a row? The order matters here. Imagine Donald, Huey, Dewey and Louie
standing in that order. If Donald and Huey swap places, that counts as a
different arrangement. Each distinct arrangement is one permutation. So how many
arrangements are there?

![All 24 arrangements of the four ducks, grouped by which duck is first. Each first duck has six possible arrangements of the other three.](/images/writings/four-duck-permutations.svg)

If we write out every permutation like we did above, we will find that there are
$4 \times 6 = 24$ four-spot arrangements. With four distinct ducks, that's
simple enough to write it all out. But what if we have $10$? $100$? $1,000,000$
distinct ducks? That's when a generalised formula can become handy! So let's go
on to understand the formula.

Let's build an arrangement one duck at a time. Who can go first? We haven't
picked anyone yet, so all four ducks are available. Each row below is one way to
start.

![Four possible starts. Donald, Huey, Dewey or Louie takes the first spot, with the other three spots still open.](/images/writings/duck-first-spot.svg)

Let's put Donald in the first spot for a moment. That leaves Huey, Dewey and
Louie for the second spot. Suppose we pick Huey for the second spot. How many
ways can we finish the arrangement?

![An arrangement starting with Donald and Huey can end with Dewey then Louie, or Louie then Dewey.](/images/writings/ducks-two-endings.svg)

<span id="choices-at-each-spot">If Dewey goes third, Louie has to go
fourth.</span> If Louie goes third, Dewey has to go fourth. We have two choices
for the third spot, and whichever duck we pick, there's just one choice left for
the last spot.

What if we'd picked Dewey or Louie second instead? Start at Donald and follow
any path from left to right. Each complete path gives you one four-spot
arrangement.

![A tree with Donald first. Three branches lead to Huey, Dewey and Louie in second place. Each splits into two possible endings, giving six paths.](/images/writings/ducks-donald-first.svg)

See how each choice of second duck gives us two ways to finish? That's why we
multiply. Three choices with two possible end states each give us
$3 \times 2 = 6$ arrangements with Donald first.

And did Donald have to go first? No! Any of the four ducks could, so we have
four choices in the first spot! That's what the four columns in our original
diagram show. Each first duck gets its own six arrangements. Counting the number
of choices we have one spot at a time, we get

{{< math >}}

\underbrace{4}_{\text{1st}} \times \underbrace{3}_{\text{2nd}} \times
\underbrace{2}_{\text{3rd}} \times \underbrace{1}_{\text{4th}} = 24

{{< /math >}}

_Note: Remember the last spot (4th spot)? No matter which duck we choose for the
3rd spot, we are only left with one other duck (one choice) that we can put in
the last spot (4th spot), hence we multiply by 1 in the 4th spot._

In a more general sense, if we are given $n$ distinct items, and we are asked to
find the number of ways to arrange them when the order matters (permutations),
this can be shown by

{{< math >}}

\underbrace{n}_{\text{1st}} \times \underbrace{(n-1)}_{\text{2nd}} \times
\underbrace{(n-2)}_{\text{3rd}} \times \cdots \times \underbrace{1}_{n\text{th}}
= n!

{{< /math >}}

At this point, we have solved the mystery for the numerator in the
[permutation formula](#permutations-formula).

So far, we've counted four-spot arrangements. Each one tells us which duck is
first, second, third and fourth. What if we only have **two spots** to fill? In
other words, how many ways can we arrange two of our four ducks in a row?

Let's keep the first two ducks in each four-spot arrangement and read them from
left to right. The first two spots form a pair and that pair is our two-spot
arrangement. We could just as easily keep the ducks in the second and third
spots, the third and fourth, or even the first and fourth. We'd get the same
count as long as we used the same two spots in every arrangement. I've chosen
the first two because they're easy to follow in the tree above. Just trace a
path and stop at the second duck.

Now let's group the four-spot arrangements by their first two ducks. The label
on each box shows one two-spot arrangement. Each row underneath shows a
four-spot arrangement that starts with that pair.

![Each box is labelled with a two-spot arrangement. In the Donald then Huey box, the two four-spot arrangements end with Dewey then Louie or Louie then Dewey.](/images/writings/duck-pair-groups.svg)

Look at the first box and cover the last two ducks in both rows. How many
different two-spot arrangements can you still see? Just one! Both rows now read
“Donald, Huey”. Those two distinct four-spot arrangements give us the same
two-spot arrangement, hence they are in the same box.

How many four-spot arrangements give us that same two-spot arrangement? In other
words, how many four-spot arrangements are in each box? Remember how we counted
the choices for each spot? Let's do that for the two spots we're leaving out.

In the first box, Donald and Huey are already in place. That leaves $4-2=2$
spots outside our count. Who can go third? Either Dewey or Louie, so we have two
choices. Once we pick one, the other has to go fourth. That's one choice. We can
fill the excluded spots in $2 \times 1 = 2$ ways, and both give us “Donald,
Huey” when we read just the first two spots.

Try it in the tree below. Stop at the second duck and you've read a two-spot
arrangement. Follow either branch to the fourth duck and you've read a four-spot
arrangement. Every pair has $(4-2)! = 2$ endings, so every box contains exactly
two four-spot arrangements.

![Each path through the second duck gives one two-spot arrangement. The two endings in the shaded group complete two different four-spot arrangements.](/images/writings/ducks-two-spot-tree.svg)

Earlier we counted $4! = 24$ four-spot arrangements. With two four-spot
arrangements in each box, how many boxes do we have?

{{< math >}}

\begin{aligned} {}^4P_2 &= \frac{4!}{(4-2)!} \\[4pt] &= \frac{\substack{24\text{
four-spot arrangements}}} {\substack{2\text{ four-spot arrangements}\\\text{per
box}}} \\[4pt] &= 12\text{ boxes } \end{aligned}

{{< /math >}}

Each box is labelled with a different ordered pair of ducks, so counting the
boxes counts each two-spot arrangement exactly once. Our 12 boxes therefore give
us 12 distinct ways to fill the two spots using our four ducks.

What if we have $n$ distinct items and want to fill $r$ spots? In the duck
example, “Donald, Huey” on a box meant that every four-spot arrangement inside
started with Donald, then Huey. Now we put $r$ items on the label. Every
$n$-spot arrangement that starts with those $r$ items in that order goes in the
same box.

How many $n$-spot arrangements go in one box? The label already fixes the first
$r$ spots. That leaves $n-r$ items, and each of the $(n-r)!$ ways to arrange
them gives us a different $n$-spot arrangement with the same label.

There are $n!$ ways to arrange all $n$ items. To find the number of boxes, we
divide that total by the number of $n$-spot arrangements in one box, $(n-r)!$.
Each box has a different label, so the number of boxes is exactly the number of
distinct $r$-spot arrangements.

{{< math >}}

\begin{aligned} {}^nP_r &= \frac{n!}{(n-r)!} \\[6pt] &=
\frac{\substack{\text{number of ways to arrange all } n \text{ items}\\
\text{when every item has a spot}}} {\substack{\text{number of } n\text{-spot
arrangements}\\ \text{in each box}}} \\[6pt] &= \text{number of
}\underset{\mathclap{r\text{-spot arrangements}}}{\underbrace{\text{boxes}}}
\end{aligned}

{{< /math >}}

That's it!

As a shortcut to finding the permutation, you do not need to apply the formula
everytime; you can just do this

{{< math >}}

\begin{aligned} {}^nP_r &= \underset{\text{one factor per spot}}{\underbrace{ n
\times (n-1) \times \cdots \times (n-r+1)}} \\[6pt] {}^4P_2 &= 4 \times 3 = 12
\end{aligned}

{{< /math >}}

In other words, we start with $n$ choices for the first spot, multiply by $n-1$
for the second, and keep multiplying by one fewer choice each time until we've
filled all $r$ spots.

---

Remember the distinct $r$-spot arrangement labels we put on our boxes? We made
each label by reading the first $r$ items in order. With our four ducks and two
spots, “Donald → Huey” meant Donald was first and Huey was second. Swapping them
gave us a different label, “Huey → Donald”.

Now suppose I ask you to choose two of the four ducks. Read those two labels
again. Which ducks did you choose in each case? Donald and Huey both times! When
all we care about is which ducks we chose, those two labels describe the same
selection. That's one **combination**.

![The permutation labels Donald → Huey and Huey → Donald both point to one combination, Donald and Huey.](/images/writings/duck-labels-to-combination.svg)

Let's use the box idea again. Imagine peeling the 12 two-spot arrangement labels
off our old boxes. Take a new box, write “Donald and Huey” on it, and put both
“Donald → Huey” and “Huey → Donald” inside. Where would “Donald → Louie” go? In
the “Donald and Louie” box, along with “Louie → Donald”. Keep going until every
label has a box. Each box below shows one choice of ducks, and each row inside
shows one way to arrange those ducks.

![Six boxes group the 12 ordered labels by the ducks chosen. The boxes are Donald and Huey, Donald and Dewey, Donald and Louie, Huey and Dewey, Huey and Louie, and Dewey and Louie. Each contains both orders of its two ducks.](/images/writings/duck-combination-boxes.svg)

Each box names the two ducks we've chosen. How many different labels can we
write with those two names? Take the “Donald and Huey” box. We have two choices
for the first name. If we write Donald first, Huey has to come second. If we
write Huey first, Donald has to come second. Either way, there's only one choice
for the second name. The same reasoning works for any pair of ducks, so we can
write $2 \times 1 = 2$ labels for each box.

Earlier we counted 12 two-spot permutations, so we have 12 labels altogether.
Now that we know each box holds two labels, we can ask the same question as
before. How many boxes do we have? We divide the total number of labels by the
number of labels in each box.

{{< math >}}

\begin{aligned} {}^4C_2 &= \frac{12\text{ labels}}{2\text{ labels per box}}
\\[4pt] &= 6\text{ boxes} \end{aligned}

{{< /math >}}

Each box represents a different choice of two ducks, so there are six
combinations.

How many boxes do we need when we choose $r$ items from $n$ distinct items?
Write one label for each $r$-spot arrangement. That gives us ${}^nP_r$ labels
altogether. Put all the labels that list the same $r$ items in the same box. How
many labels does each box hold? Those same $r$ items can appear in $r!$
different orders, and each order gives us one label. To find the number of
boxes, we divide the total number of labels, ${}^nP_r$, by the number of labels
per box, $r!$. Each box represents one combination, which gives us the
[combination formula](#combinations-formula).

{{< math >}}

{}^nC_r = \frac{{}^nP_r}{r!} = \frac{n!}{r!(n-r)!}

{{< /math >}}

---

## TL;DR

Think of the count in three levels. Each time we group things into boxes, we
divide the total we started with by how many go in each box.

1. **Full arrangements.** Fill all $n$ spots with $n$ distinct items. There are
   $n!$ ways to do this.
2. **Permutations.** Use the first $r$ items, in order, as the label on each
   box. The remaining $n-r$ items can be arranged in $(n-r)!$ ways, so each box
   holds $(n-r)!$ full arrangements. That gives us $n!/(n-r)!$ boxes, one for
   each distinct $r$-spot arrangement.
3. **Combinations.** Take the labels from level 2 and put those with the same
   $r$ items in the same box, regardless of order. Each new box holds $r!$
   labels, one for each order of those items. Divide the permutation count by
   $r!$ to get the number of boxes, one for each distinct selection.

Happy Permuting and Combinating :)!
