---
date: "2026-12-13T21:59:21+03:30"
draft: false
title: "Is Bitcoin Insecure Against Quantum Computers? Part 2, Elliptic Curve Cryptography"

tags: ["Elliptic Curve Cryptography", "Cryptography", "Quantum Computers", "Pollard Rho", "Shor Algorithm"]
summary: "How can quantum computers break the algorithm behind Bitcoin's cryptography? What algorithm do they use for this purpose?"
---

{{< katex >}}

## What is ECC?

In the [last post](https://artinzareie.github.io/blog/is-bitcoin-insecure-against-quantum-computers-shors-algorithm/)
, I talked about how Quantum Computers might be able to break integer factoring and make RSA insecure. However,
as many of you might already know, current Bitcoin does not rely on integer factoring; it uses an abelian group
called [**elliptic curve**](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) instead.

### What is an Elliptic Curve?

An Elliptic Curve is any curve in form of:

$$
y^2 = x^3 + ax + b
$$

![\(y^2 = x^3 + 7\) curve](elliptic_curve.png)

This curve has a very special property: If a line intersects the curve twice, it is guaranteed
that it intersects at a third point as well. That's not magic, that's the natural property
of a third degree equation! Although, the roots might be repeated.

There's also another condition: No singular points. I don't want to get into the details, but,
we can check \(4a^3 + 27b^2 \neq 0\).

We'd like to form an [abelian group](https://en.wikipedia.org/wiki/Abelian_group) using this curve. How,
you might ask? First, we shall define addition:

#### Elliptic Curve Addition

Suppose that \(P = (x_P, y_P)\) and \(Q = (x_Q, y_Q)\) are two arbitrary points on the elliptic curve,
hence satisfying the equation. We'd like to introduce \(R = P + Q\). The addition is defined as the reflection
of the third intersection of the secant line \((P, Q)\). In other words, a secant line passes through \((P, Q)\):

$$
m = \frac{y_P - y_Q}{x_P - x_Q}
$$

Then:

$$
v = y_P - mx_P
$$

And:

$$
y = mx + v
$$

is the aforementioned line. We also know that \(y^2 = x^3 + ax + b\). So now we can find the point \(R\):

$$
y^2 = m^2x^2 + 2mvx + v^2 = x^3 + ax + b
$$

Then, we move everything to one side and given that we know two of the roots already:

$$
x^3 - m^2x^2 + (a - 2mv)x - v^2 + b = (x - x_P)(x - x_Q)(x - x_R) = 0
$$

We know that the coefficient for \(x^2\) is \(-m^2\) and \(-(x_P + x_Q + x_R)\). Hence:

$$
x_R = m^2 - x_P - x_Q\newline y_R = -mx_R - v
$$

If \(P = Q\), use the derivative of the curve, the slope of the tangent line at \(P\).
Why negative? Because that's the only way we get a consistent addition.

Anyways, addition requires a zero as well. How, you might ask? Suppose that \(\mathcal{O}\)
is a point lying at infinity. It doesn't need to be really on the curve, suppose it is.
So, this point has an infinite \(y\).

Then, if we take this point into our calculations, if we draw the line between
this point and an arbitrary point \(P\), we will get a vertical line that connects
\(P\) and its reflection. The reflection of its reflection is \(P\) itself, so \(\mathcal{O}\)
acts as the zero of our group.

Then, we need negation. We already know what 3 points form a vertical line: \(P, (x_P, -y_P), \mathcal{O}\)
. Let's call the second one \(-P\). If we put \(P\) and \(-P\) inside addition, we'll get \(\mathcal{O}\) out.
So, we have both negation and zero now!

Multiplication is also obvious. \(kP = (k-1)P + P\). This is simply a recursive definition.

Right? Ready for jumping into the cryptographic details?

#### Modulo P!

Now, we refine the curve, since we're working with integers. We should choose a large prime number \(p\),
and we refine the formula as follow:

$$
y^2 \equiv x^3 +ax + b \mod p
$$

This changes the group from operating on \(\mathbb{R}\) to the finite field \(\mathbb{F}_p\).
Also, swap division in \(m\) for modular multiplicative inverse. As simple as that!

This way, we will be working purely with integers, and will not have to deal with real number
problems.

#### Multiplication is simple, division is not!

Now suppose that we have a point \(G\), an integer \(d\), and \(Q = dG\).
Given \(d\) and \(G\), computing \(Q\) is trivial and can happen very easily. So many methods to do so.

What if we have \(Q\) and \(G\), and want to find \(d\)? Obviously, we can't just write \(d = \frac{G}{Q}\).
What even does that mean? Like, how do you divide two vectors to get an integer? See? Doesn't make sense.

This difficulty is what made ECC sound interesting to mathematicians. Let's crack it together!

In cryptography, \(d\) is used as the private key and \(Q\) is used as the public key. The exact
cryptographic details aren't important here though; I just want to discuss how to obtain the private
key using the public key.

### Reversing the multiplication

Stop and think. What's the easiest way to find \(d\)?

#### Bruteforce

Simply, iterate until you get the right answer:

```python
for d in range(1, 1e10):
    if d * G == Q:
        print("Found d!")
        break
```

Stupid, huh? What if \(d\) is really large?

#### Pollard's Rho, Classical Computers

> [!NOTE]
> First things first, since we're using integers modulo \(p\), we have finitely many points.
> That means, in the subgroup that has \(kG\), the multiples of \(G\) in it, the sequence
> \(\{G, 2G, 3G, ...\}\) will repeat itself after \(n\) elements. That means, \(nG = \mathcal{O}\).

On the other hand, if you have two distinct integer pairs \((a, b)\) and \((c, e)\) such that:

$$
aG + bQ = cG + eQ
$$

That means:

$$
(a + bd)G = (c + ed)G \newline a + bd \equiv c + ed \mod n
$$

After rearrangement:

$$
a - c \equiv (e - b)d \mod n \newline d \equiv (a - c)(e - b)^{-1} \mod n
$$

As simple as that. So, all we have to do is finding a collision. You remember the previous
post? Right! Quantum computers excel at finding collisions! So, first let's make a method
that can translate the problem in finding periodic collisions, i.e., **Pollard Rho**.

we'd like to form a sequence \(\{X_k\}\), a sequence of points on the curve in form of
\(X_k = a_kg + b_kq\). to do so, we use 3 rules that are chosen based on the current
\(x\) coordinate:

1. if \(x_{k - 1} = 3q\), \(a_{k} = a_{k - 1} +1 \mod n\) and \(b_k = b_{k - 1} \mod n\).
2. if \(x_{k - 1} = 3q + 1\), \(a_{k} = 2a_{k - 1} \mod n\) and \(b_k = 2b_{k - 1} \mod n\).
3. if \(x_{k - 1} = 3q + 2\), \(a_k = a_{k - 1} \mod n\) and \(b_k = b_{k - 1} + 1 \mod n\).

That's just a pseudo-random function that randomly generates the desired points. You can choose
any other function as long as it makes the desired \(\rho\) shape; that's just one of the many
choices.

Starting from a random \((a, b)\) pair, the probability of getting at least one collision
gets as high as 0.5 at around \(\sqrt{n}\) iterations.
This is great, it weakens the algorithm against classical algorithms,
but that's out of the question for now.
We're interested in knowing how can quantum computers crack it! So, let's refine our approach.
We shall be using Shor's algorithm again!

### Shor's Algorithm For Finding \(d\)

We again exploit the periodicity of a function:

$$
f(u, v) = uG + vQ = (u + vd)G
$$

Given \(u, v \in \{0, 1, ..., n - 1\}\). This function is periodic. It repeats itself in some direction.
Let's name that direction as the vector \((\Delta u, \Delta v)\). Hence, we have:

$$
f(u + \Delta u, v + \Delta v) = f(u, v) \newline u + \Delta u + (v + \Delta v)d \equiv u + vd \mod n
$$

Hence:

$$
\Delta u + \Delta vd \equiv 0 \mod n \rightarrow \Delta u \equiv -d\Delta v \mod n
$$

That given, if we set \(\Delta v = 1\), the smallest nonzero value possible,
every non-changing shift in the \((u, v)\) vector is an integer multiple of \(\omega = (-d, 1)\).

And the converse is also true. Every shift along that vector doesn't change the resulting \(X\).
Thence, if we either find \(\omega\) or a collision can give us the private key.

#### Registers

We use three different qubit sets (registers). The first one holds u (register 1),
the second one holds v (register 2), and the third one holds \((x_X, y_X)\) (register 3),
all initialized to \(\ket{0}\).

#### Workflow \& Wave Functions

Let's assume that \(n\) is stored in \(m\) bits.
We initialize the first two registers to hold uniform probability over all possible numbers:

$$
\ket{\psi} = \frac{1}{2^m} \sum_{u = 0}^{2^m - 1} \sum_{v = 0}^{2 ^ m - 1}\ket{u}\ket{v}\ket{0}
$$

Then, we use quantum circuits to entangle the third register as the result for the first two:

$$
\ket{\psi} = \frac{1}{2^m} \sum_{u = 0}^{2^m - 1} \sum_{v = 0}^{2 ^ m - 1}\ket{u}\ket{v}\ket{uG + vQ}
$$

Then, we **measure register 3**. This collapses its wave function to some random point, and the \((u, v)\)
registers are in a superposition of all possible vectors that produce that specific point.

Now like before, we only need to find the corresponding period for \(u\). The fundamental period
is our secret key!

Let's say we get some point \(P = c_0G\) from collapsing register 3.
The superposition is now:

$$
\ket{\psi} = \frac{1}{\sqrt{n}} \sum_{v = 0}^{n - 1}\ket{(c_0 - vd) \mod n}\ket{v}\ket{P}
$$

You can figure out the rest if you understood the idea of the first post. I'll leave it to you.

## Afterword:)

So, after all of this, I should say that, all of the thing I said is just theory and nothing
has been cracked yet. Actually, we might be years behind creating a quantum computer capable of
performing the discussed algorithms. Don't worry. Buy your Bitcoin. And, funny enough, this is
ECC's vulnerability, not Bitcoin's. If it is cracked someday, you'll have many many bigger problems
than "my Bitcoin is stolen"! Go buy your Bitcoin. You can swap Bitcoin and your wallet's algorithm.
