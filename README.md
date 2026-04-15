# ai-with-ts

This repository documents a practical path for learning and building AI systems using TypeScript.

Project goals

- Share a focused roadmap for learning AI concepts while using the TypeScript ecosystem.
- Provide examples, starter templates, and recommended tooling for inference, model integration, and deployment with TypeScript.

What you'll find here

- A learning roadmap adapted for TypeScript developers.
- Quickstart guides for Node.js/TypeScript AI projects.
- Examples using TensorFlow.js, ONNX Runtime, and JavaScript/TypeScript wrappers for popular models.

Getting started (quick)
Prerequisites: Node.js (>=18), npm or pnpm, and `ts-node` or a TypeScript build step.

Example setup (npm):

```
npm init -y
npm install typescript ts-node @types/node --save-dev
npm install @tensorflow/tfjs-node onnxruntime-node
npx tsc --init
```

Recommended libraries

- `@tensorflow/tfjs-node` — train or run TF models in Node.js.
- `onnxruntime-node` — run ONNX models with native performance.
- `@xenova/transformers` or `transformers.js` — browser/Node inference for transformer models.
- `langchain` / `langchainjs` — building LLM-driven applications in JS/TS (where applicable).

Next steps

- See [roadmap.md](roadmap.md) for a structured learning path and TypeScript-focused project ideas.
