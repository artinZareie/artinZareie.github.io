---
date: "2026-12-12T16:30:13+03:30"
draft: false
title: "Is Bitcoin Insecure Against Quantum Computers? - Part 1—BQP Complexity"

tags:
  ["Integer Factoring", "Cryptography", "Quantum Computers", "Shor Algorithm"]
summary: "How can quantum computers factor a number into its prime factors?"

math: true
---

{{< katex >}}

## Why Bother?

Recently, [a warning from NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
resulted in a plummet in the price of Bitcoin. Why is that? And what is the problem exactly?

I got a little curious and decided to study about the cryptography system behind blockchains and how they work.
In this post, I am going to re-explain what I learned in a language I understand,
and maybe someday someone finds it useful.

## What Makes Quantum Computers Powerful?

First things first, one might ask: "What does make quantum computers special in cracking passwords"?
The key lies in the probabilistic nature of quantum computers that enables them solving a certain class
of problems. What class do you ask? Let's take a look at a summary of problem classes in CS:

### Time Complexity Classes

#### Polynomial (P) Class

This is the most-known class of computers, and it's the class that a **Deterministic** Turing Machine (DTM) can solve
in polynomial time w.r.t. the input size. Modern computers can usually solve these problems efficiently.
On the other hand, we have NP problems (stands for **Nondeterministic Polynomial**, _not_ **Not Polynomial**!!!),
in which a non-deterministic Turing Machine (NTM) can solve in polynomial time w.r.t. input size.

#### Bounded-error Probabilistic Polynomial (BPP) Class

This class refers to a family in which don't give the certain result, but give a result with
some probability of being incorrect (called error), polynomial in input length.

For example, I might write some code that
can tell me if a number is prime, but the answer is correct at least \( \frac{2}{3} \) of times,
and that algorithm is randomized, meaning the result depends on the seed.

Another property of this complexity class is that: the error margin is no larger than \( \frac{1}{3} \).
Meaning we get an error at most in a third of the trials.

Then, in this set, how do we make sure that the result is accurate? The solution is simple,
repeat in \( k \) trials, and hence the probability of getting a wrong answer every single
time falls below \( (\frac{1}{3})^k \), which gets smaller as \( k \) grows.

Although, here, \( \frac{1}{3} \) is arbitrary and any number below 0.5 works fine.

To be more accurate though, in a decision problem,
if we have mixed results, i.e., both incorrect and correct
solutions across trials, how do we decide?

The solution is again, to run in an odd number of trials, and take majority.
Here, what's the probability of getting a correct solution? We'll use the
Binomial distribution:

Assume \(p\) is the probability of getting a correct answer in one trial,
and \(q = 1 - p\) is the probability of getting an incorrect answer. We
shall repeat the trial \(k = 2n + 1\) times, and then take the majority.
Since \(k\) is odd, there's no tie.

$$
X \sim \text{Bin}(k, p)
$$

\(X\) counts the number of correct trials, hence:

$$
\text{Pr}[X = j] = \binom{k}{j}p^jq^{(k - j)}
$$

Then, we would like to compute the probability of \(X > n\):

$$
P_{\text{majority}} = \sum_{j = n + 1}^k \binom{k}{j}p^jq^{(k - j)}
$$

And, here, I don't want to get into the details, long story short,
one can use the [Hoeffding Inequality](https://en.wikipedia.org/wiki/Hoeffding%27s_inequality)
to prove that the probability grows exponentially as \(k\) grows.

#### Bounded-error Quantum Polynomial (BQP) Class

This is the class that concerns everyone; this is the class
that makes breaking RSA and ECC possible!

In short, this is very similar to the BPP class, and the only difference
is in that quantum computers can solve these problems in polynomial time.
Intuitively, this class is a superset of P and BPP:
\(\text{BQP} \supseteq \text{BPP} \supseteq \text{P}\)

The magic happens here; quantum computers use the uncertain nature
of quantum particles, interference, etc., and as a result, can search large spaces.
Using them, factorizing an integer becomes possible.

To put it very vaguely, because I myself can't understand it in details,
wrong answers work like noise in qubits and cancel out each other's amplitude,
while the correct answers reinforce each other and add up. Of course, this
explanation is very vague, so let's find a better explanation together
in the rest of this article.

## Shor's Algorithm

Let's commence our journey using the most famous problem in cryptography:
Given a composite integer \(N\), can we find a nontrivial prime factor of it?

### Simplest Method

What's the simplest way to find this factor? Well, it's so simple:

```python
for i in range(2, sqrt(N) + 1):
    if N % i == 0:
        print(f"Hooray! Found a factor {i}")
        break
```

However, the input size is \(b = \lceil \log_2{N} \rceil\), the number
of bits \(N\) uses. We should try \(2^{\frac{b}{2}}\) divisibility
tests to find a single factor, and the run time doubles with each bit added.

### Classical Formulation

Another approach is to reformulate the problem and use a method very similar to Pollard's rho
method, i.e., use a periodic function that repeats itself and exploit
it to find a factor.

First, pick a random integer \(1 < a < N\), and compute \(\text{gcd}(a, N)\).
If they share a common factor, then good, you got lucky and just factored \(N\)
randomly. If not, however, we define the following function:

$$
f(x) = a^x \mod N
$$

Since the function has at most \(N\) outputs, due to the pigeonhole principle,
it will eventually repeat itself somewhere. That is where the name "Rho" in Pollard's
rho come from.

![Rho](rho.webp)

The idea is simple. Suppose that this function has a period of \(r\), hence we have:

$$
f(r + 1) = f(1) = a \mod N
$$

We can infer that:

$$
a^{r + 1} \equiv a \cdot a^{r} \equiv a \mod N
$$

That means \(a^r \equiv 1 \mod N\). Now, if \(r = 2k\):

$$
a^r - 1 \equiv 0 \rightarrow (a^{r / 2} - 1)(a^{r/2} + 1) \equiv 0 \mod N
$$

Thus either \(\text{gcd}(N, a^{r / 2} - 1) \neq 1\) or \(\text{gcd}(N, a^{r / 2} + 1) \neq 1\),
we have found at least one non-trivial factor.

> [!WARNING]
> If \(a^{r/2} \equiv -1 \mod N\), then \(a^{r/2} + 1 = kN\), we haven't found anything useful, just rerun
> with a new \(a\).

### The Quantum Trick!

This is where it gets hard. I suggest studying [quantum superposition](https://en.wikipedia.org/wiki/Quantum_superposition),
[quantum interference](https://en.wikipedia.org/wiki/Wave_interference#Quantum_interference)
and [entanglement](https://en.wikipedia.org/wiki/Quantum_entanglement)
beforehand.

#### The Quantum Notation

Since I am a CSE student, I am naturally familiar with linear algebra, but not
the bra-ket notation physicists use. Thus, I explain it for you too:

The "ket" symbol:

The ket symbol is like \(\ket{\psi}\), and is simply a column vector.
For example: \(\ket{0} = \binom{1}{0}\) and \(\ket{1} = \binom{0}{1}\).

We use the ket symbol to express quantum states. So, we could say:

$$
\ket{\psi} = \alpha \ket{0} + \beta \ket{1}
$$

Where \(\alpha\) and \(\beta\) are complex numbers called "probability amplitude".
We use complex numbers to account for interference, the phase of each demonstrates
the phase of its wave function.

And, finally, when we collapse a state by observation, the probability of getting a 0 is:
\(|\alpha|^2\). Likewise, the probability of observing a 1 is \(|\beta|^2\),
and hence \(|\alpha|^2 + |\beta|^2 = 1\). This is called [Born Rule](https://en.wikipedia.org/wiki/Born_rule).

> [!NOTE]
> We don't need the bra symbol in this article. Oh, what an odd name...

#### Quantum Registers

Now that we can represent the state of a single quantum bit,
let's represent a quantum register. Let's say our register \(x\) has
\(m\) qubits. We represent that register using a complex vector of
size \(2^m\). The \(i\)th index represents the probability amplitude
for \(x\) collapsing to \(i\).

$$
\ket{\psi} = \begin{pmatrix} \alpha_0 \\ \alpha_1 \\ \alpha_2 \\ \vdots \\ \alpha_{2^m - 1} \end{pmatrix}
$$

I myself have a little bit of problem understanding what is "probability amplitude"
exactly, so if you can explain it better or know a good resource, [send me an email](mailto:artin.zareie@yahoo.com).

The state of these \(m\) bits can be expressed as tensor product, for example for \(m = 2\):

$$
|\psi_1\rangle \otimes |\psi_2\rangle =  \begin{pmatrix} \alpha_1 \\ \beta_1 \end{pmatrix} \otimes \begin{pmatrix} \alpha_2 \\ \beta_2 \end{pmatrix}  =  \begin{pmatrix}  \alpha_1 \begin{pmatrix} \alpha_2 \\ \beta_2 \end{pmatrix} \\ \beta_1 \begin{pmatrix} \alpha_2 \\ \beta_2 \end{pmatrix}  \end{pmatrix} = \begin{pmatrix}  \alpha_1 \alpha_2 \\ \alpha_1 \beta_2 \\ \beta_1 \alpha_2 \\ \beta_1 \beta_2  \end{pmatrix}
$$

For example:

$$
\ket{00} = \ket{0} \otimes \ket{0}
$$

And the probability of getting \(i\) after observation is \(|\alpha_i|^2\); therefore:

$$
\sum_{i=0}^{2^m - 1}|\alpha_i|^2 = 1
$$

It's pretty much intuitive. If you want a 00, both bits must collapse to 0. They're independent.

> [!NOTE]
> I am skipping a little bit of technicalities like [Hadamard gate](https://en.wikipedia.org/wiki/Quantum_logic_gate),
> but they might help you a lot understand the logic.

#### The Algorithm

Shor's algorithm uses 2 registers;

1. Register 1: A \(m\)-bit register used for superposition of all possible \(x\)
   until we are sure there's a repetition (e.g. \(2^m \ge N\) is more than enough, but doesn't have enough resolution for QFT).

2. Register 2: Another \(n\)-bit register, \(n\) is sufficient for representing \(N\).

Both registers start at a state of absolute 0, hence their
states are \(\underbrace{|0\rangle \otimes \cdots \otimes |0\rangle}_{m \text{ times}}\)
and \(\underbrace{|0\rangle \otimes \cdots \otimes |0\rangle}_{n \text{ times}}\).

First, we apply the Hadamard gate to all bits of the first register, hence having
a uniform superposition of all possible numbers. Collapsing this register results in
a pick from a uniform distribution from \(0\) to \(2^m - 1\). Let's call this system's state \(\psi\) (for both regs):

$$
\psi = \frac{1}{\sqrt{2^m}} \sum_{x = 0}^{2^m - 1} \ket{x}\ket{0_n}
$$

(The two consecutive kets are the tensor product mentioned earlier, and
\(0_n\) is a 0 of \(n\) bits, from the second register).

Then, using quantum entanglement and the black magic physicists brought to us,
a quantum circuit can now compute the result of all possible values for us:

$$
\psi = \frac{1}{\sqrt{2^m}} \sum_{x = 0}^{2^m - 1} \ket{x}\ket{a^x \mod N}
$$

That means, if we observe each of the two registers, the other one collapses
to the corresponding value. Observe the first one and you'll get a random
draw plus its result, or pick the second, you'll get a random result, AND!!!!:
**all the possible \(x\)'s that generate that result**
They're fused to work correctly.

That is the important part, since if you collapse register 1, you'll get
only one value, but if you collapse the second one, you get all possible
values.

We first collapse the second register.
We can use that information to find the period \(r\), since the state is
now a superposition of all the possible values that make that result:

$$
\psi = \frac{1}{\sqrt{T}} (\ket{x_0} + \ket{x_0 + r} + \ket{x_0 + 2r} + ... + \ket{x_0 + (T - 1)r})
$$

Here, \(T\) is the number of valid \(x\)s.

#### Fourier Transform, Again!

Pretty much, anything cool involves a Fourier Transform somewhere.
Shor's algorithm is not an exception either. What does the Fourier
Transform give us? The frequency, a.k.a. the period of a signal.
The Quantum Fourier Transform (QFT) works just like that. Given
a wave function, it gives us its period/frequency. We can use it
to extract the period. How? I'd keep that the topic of another blog post.

Just for reference, it is mathematically equivalent to changing the state for register 1 to:

$$
\text{QFT}\ket{x} = \frac{1}{\sqrt{2 ^ m}} \sum_{y = 0}^{2^m - 1} e^{2\pi ixy / {2^m}} \ket{y}
$$

It's pretty much similar to the discrete version, DFT. The idea is that, when the probability
repeats at some frequency, the frequency is amplified by the transform, but when they don't,
they cancel out.

Then, we collapse the state of register 1. It is very very likely that we get some harmonic
of the period \(c \approx k\frac{2^m}{r}\), for \(k\) being an integer. By some chance, we might
get something that is not correct, since not all other frequencies cancel out perfectly, that's where
trial comes in. We now know \(c\) and \(m\), but not \(k\) nor \(r\).

To find them, we use a classical algorithm to find the best rational approximation of \(\frac{c}{2^m}\),
and that becomes our guess for \(\frac{k}{r}\). However!!! \(k\) and \(r\) might share a common factor,
that means we might get the wrong \(r\). We simply check if it's correct, and if it is not, we run another
trial. As simple as that.

**Bonus**: Not sure how, but QFT works in \(\mathcal{O}(m^2)\) time.

And the rest is just like before. If \(r\) is even (50% chance), we're lucky,
we've found a solution. If not, we repeat using a new \(a\). There's also
a small chance that QFT finds the wrong \(r\) after collapsing, since it
uses interference not a deterministic algorithm, so we have to repeat
the algorithm even with a single \(a\) to ensure we've found the correct
\(a\), this is the probabilistic part I've talked about earlier.

## Finally, Is Bitcoin Cracked Yet?

TL;DR no. But the details belong to another post about ECC. For now, just know
that the equipment is not an ordinary thing you'd buy, there haven't been
any quantum computers capable of doing this yet! And the vision is not
very promising either. It's a possibility though. And, we can always
swap algorithms for post-quantum versions...
