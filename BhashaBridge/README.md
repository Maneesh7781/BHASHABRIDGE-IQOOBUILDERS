# BhashaBridge 🌉
### Your voice-first assistant for understanding government forms

BhashaBridge helps people understand government forms, notices, and application instructions in an Indian language they are comfortable with.

A user can photograph or upload a document, choose a language, listen to a plain-language explanation, ask follow-up questions by voice, and receive a checklist of information or supporting documents mentioned in the document.

> **Project status:** Idea / MVP proposal. This repository currently contains the project brief and implementation plan; it does not claim that a working app has already been built.

## The problem

Government forms and official notices can be difficult to understand because they may use formal language, unfamiliar terminology, or a language the reader is not comfortable with. This can make routine public services harder to access.

## The solution

BhashaBridge turns a document into an understandable, voice-guided experience:

1. **Capture** – Take a photo of a form or upload a document.
2. **Extract** – OCR reads the document text.
3. **Explain** – AI explains sections in simple language in the selected Indian language.
4. **Ask** – Users ask questions by typing or speaking.
5. **Prepare** – The app creates a checklist and can help draft answers for the user to review.

**BhashaBridge does not submit forms, provide official decisions, or act on behalf of the user.** Users remain in control of every answer and submission.

## Core MVP features

- Camera capture and document upload
- OCR text extraction
- Language selection
- Section-by-section plain-language explanations
- Text-to-speech playback
- Voice or text questions
- Checklist of required information and documents, based only on the supplied document
- Draft answers that the user can review and edit

## Example demo flow

1. Open a sample government form.
2. Capture or upload it.
3. Select a preferred language.
4. View and listen to a simple explanation of each section.
5. Ask: “What does this section mean?”
6. View a checklist of details/documents the form asks for.

Use a public sample or fictional form for demos. Avoid uploading real identity documents or personal information.

## Proposed technology

| Layer | Proposed technology |
|---|---|
| Mobile app | Flutter (Android-first MVP) |
| OCR | Google ML Kit Text Recognition |
| AI explanations | Gemini API |
| Speech input | Android speech recognition / supported speech API |
| Spoken output | Android Text-to-Speech |
| Optional backend | Java + Spring Boot |
| Optional storage | Local-first; backend storage only if genuinely needed |

The stack is a proposal and can be adjusted during implementation. API keys must be kept out of the mobile app and source control; use a secure backend for production secrets.

## High-level architecture

```text
Mobile App
   |
   +--> Camera / Document Picker
   |
   +--> OCR Text Extraction
   |
   +--> Language Selection
   |
   +--> AI Explanation Service
   |       |
   |       +--> Simplified section explanations
   |       +--> Follow-up Q&A grounded in extracted text
   |       +--> Checklist / draft answers
   |
   +--> Text-to-Speech + Speech Input
```

## Safety, privacy, and trust

- Explain information; do not submit forms or make decisions for users.
- Clearly distinguish text found in the document from AI-generated explanations.
- Tell users when OCR is uncertain and let them correct extracted text.
- Do not invent eligibility rules, deadlines, fees, or required documents.
- Encourage users to verify important details with the relevant official department.
- Minimize data collection and avoid storing uploaded documents by default.
- Do not use real personal documents in public demos or test data.

## Suggested development milestones

- [ ] Create Flutter app and language-selection screen
- [ ] Add camera capture and document upload
- [ ] Integrate OCR and show extracted text for correction
- [ ] Add AI-powered section explanations
- [ ] Add text-to-speech playback
- [ ] Add voice questions and answers
- [ ] Generate a document-grounded checklist
- [ ] Test with sample forms and multiple languages
- [ ] Add privacy notices, error handling, and accessibility checks

## Repository structure (planned)

```text
BhashaBridge/
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── PRODUCT_BRIEF.md
    ├── MVP_PLAN.md
    └── DEMO_SCRIPT.md
```

## Demo limitations

This repository is currently a concept and planning package. The technology choices are proposed, not completed integrations. Do not present the listed features as implemented until they have been built and tested.

## Contributing

Ideas, usability feedback, language-quality testing, and accessibility suggestions are welcome. For contributions, open an issue describing the proposed change before submitting a pull request.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
