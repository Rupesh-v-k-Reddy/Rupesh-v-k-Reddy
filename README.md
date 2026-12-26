# Hi, I’m Rupesh Reddy 👋

I’m a full-stack developer and photographer. Lately I’ve been studying how distributed systems recover from overload and building tools that let AI models challenge each other’s reasoning.

[LinkedIn](https://www.linkedin.com/in/rupesh-reddy-344090114/) · [Instagram](https://www.instagram.com/_rupeshreddy_/) · [X](https://twitter.com/_Rupesh_)

## When retries prevent recovery

A traffic spike ends, but the service is still overloaded. Can clients keep it there just by retrying failed requests?

I built a simulator and a gRPC testbed to explore that question. One experiment compares two ways to spend 750 milliseconds. Each retry can get a fresh deadline, or all attempts and the time between them can share one deadline.

[Explore the experiments](https://github.com/Rupesh-v-k-Reddy/retry-metastability) · [Verify the archived results](https://github.com/Rupesh-v-k-Reddy/retry-metastability#quick-verification)

## Corum

What happens when three AI models review the same evidence and disagree?

In [Corum](https://github.com/Rupesh-v-k-Reddy/Corum), my independent fork of [T3 Code](https://github.com/pingdotgg/t3code), each model answers independently, then critiques the others’ arguments anonymously. You can follow an objection back to the claim it challenges and see where the models still disagree after the debate.

## More of my work

- [React Template](https://github.com/Rupesh-v-k-Reddy/React_Template) — A small starter for React projects using Vite.
- [Data structures](https://github.com/Rupesh-v-k-Reddy/DSA) — My implementations in Python.
