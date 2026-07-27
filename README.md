# Flexy API

Flexy API is a modern, AI-powered mock data generator built with Next.js 15, React 19, and TypeScript, designed to turn simple prompts and schema ideas into realistic, production-ready JSON in seconds. Integrating language models via the OpenAI SDK and Hugging Face, it goes beyond static generators by allowing developers to describe a context and define a structure, receiving meaningful, context-aware mock data through a simple API-first workflow. Whether you need user profiles, product catalogs, or custom datasets for prototypes and tests, Flexy API accelerates development cycles with high flexibility and control.

## Project idea

In many development scenarios, it is necessary to generate fake or sample data quickly: user profiles, products, recipes, lists, records, and much more. Flexy API solves this with a simple and powerful approach: the developer provides a context, defines the desired structure, and receives a formatted JSON response generated automatically by artificial intelligence.

This makes the project especially useful for product teams, developers, and anyone who needs realistic mock data to accelerate creation and validation workflows.

## Key features

- Automatic JSON generation from context and schema
- Support for multiple AI providers for greater flexibility
- Simple and intuitive endpoint for use in applications and scripts
- Parametrizable structure for different data types
- Output ready for use in frontend, backend, and testing projects
- Architecture designed to be expanded with new features and integrations

## Technologies used

The project was developed with a modern and efficient stack:

- Next.js 15 for the application structure and server-side rendering
- React 19 for the user interface
- TypeScript for stronger safety and productivity during development
- OpenAI SDK for language model integration
- Hugging Face as an alternative AI provider
- ESLint and quality tools to keep the code organized and reliable

## How it works

The Flexy API flow is simple:

1. The user provides a context such as "recipes", "users", "products", or "cars".
2. Defines the desired fields through structured parameters with optional types.
3. Optionally specifies the number of items to generate.
4. The server processes the request, queries an AI provider, and returns a JSON response ready for use.

This model makes mock data generation faster and more accessible without the need to build static files or complex scripts.

## Example usage

Below is an example request for the main endpoint:

```bash
curl "http://localhost:3000/api/json?context=recipes&params=name:str+servings:int+ingredients{quantity+ingredient}+countryOfOrigin&jsonlen=6"
```

This example generates a list of recipes with fields organized in a JSON format that is easy to consume.

## Why this project stands out

- Simple and direct user experience
- High flexibility for different types of data
- Excellent for prototyping and testing
- Significant reduction in manual mock data creation
- Modular architecture that is easy to extend
- Strong potential to evolve with new integrations and advanced features

## Project structure

The project organization was designed to separate responsibilities clearly:

- app/page.tsx: main application interface
- app/api/json/: endpoint logic and AI provider integration
- app/docs/: additional project documentation

## How to run locally

To run the project in your environment, follow these steps:

```bash
npm install
npm run dev
```

Then open the local address provided by Next.js in your terminal.

## Next steps

Flexy API has strong potential to grow with new features such as:

- support for more AI providers
- authentication and usage limits
- ready-made templates for specific scenarios
- interactive documentation and richer examples
- improvements in response validation and security
- migration from query parameters to a request body format for more precise schema definition
- reduced AI randomness through richer structured prompts and clearer expectations
- support for inline comments and detailed constraints inside the schema payload to guide generation more accurately

A future version of the API may support requests like this:

```yaml
POST /api/json
Content-Type: application/x-ai-schema

context: recipes
jsonlen: 5
params:
  name: str
  price: decimal
  available: bool
  ingredients:
    - name: str
      quantity: int # no need to specify units, use the SI unit system
  countryOfOrigin: str # must be capitalized and not abbreviated
```

> you can comment in lines to send informations about how AI must treat each content

## Summary

Flexy API is a practical, modern, and scalable solution for dynamic JSON generation with artificial intelligence. It combines ease of use, technical flexibility, and significant value for anyone who needs mock data quickly and efficiently.
