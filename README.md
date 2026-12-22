# Bristol CS msc-summer-project (Individual)

[繁體中文版](README_zh.md)

This project takes an HCI (Human-Computer Interaction) research direction, focusing on combining real user needs with AI applications.
A Streamlit interface prototype connected to an LLM turns unstructured veterinary clinical notes and treatment decisions into two different types of explanation.
The research examines which type of explanation best helps pet owners understand veterinary decisions, with the aim of improving future vet-owner communication.

Tech stack: Python, Streamlit, OpenAI API integration, JSON Schema

## Background and Research Questions
Inspired by my own needs as a pet owner, this project addresses the information asymmetry many owners face: they  do not understand the reasons about why the vet made a given decision.
This project compares two explanation styles: "causal" (why this treatment was chosen) and "contrastive" (why this treatment rather than the other one, focusing on the difference between them).

- RQ1: Compared with causal explanations, do contrastive explanations reduce pet owners' cognitive load?
- RQ2: Do owners' trust and satisfaction differ between the two explanation types?

## Key Technical Work
- Designed a three-phase prompt pipeline, so errors are easy to locate and each phase has its own control mechanism
- Defined JSON schemas and used structured outputs to validate the result of every phase
- Built a decision tree and a principle table to control explanation content, so the model only selects and assembles, reducing hallucination risk
- Built the owner portal in Streamlit (case switching, explanation type switching, glossary of medical terms, original note)
- Ran a two-stage user study: the interface was refined based on formative-study needs and preference feedback, and the final design was validated using HCI methods

## How It Works
- Input: the original veterinary clinical note
- Phase 1: feature extraction (extraction only; each field carries a source quote and a status for traceability)
- Phase 2: foil selection (traverses the decision tree; the basis of each decision is recorded)
- Phase 3: generates causal and contrastive explanations of comparable length (the content is tailored to each case)

Each phase has a single responsibility, and every output is saved as JSON for debugging and reproducibility.

## Getting Started
    git clone [repo url]
    cd [repo]
    pip install -r requirements.txt
    echo "OPENAI_API_KEY=your_key" > .env   (never commit this file)
    streamlit run prototype.py

## Data Usage
- Cases come from PetEVAL, a de-identified and publicly available dataset (the original data was collected under ethics approval from the University of Liverpool)
- The pet names shown in the interface are fictional

## Future Work
Interactive or conversational interface, integration with clinical workflows, RAG-based knowledge grounding, applying to more diseases, and long-term follow-up studies
