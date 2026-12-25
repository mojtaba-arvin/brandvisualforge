# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the BrandVisualForge product concept. It is not an approved execution plan, technical specification, architecture, or release gate.

## Users and creative workflow

- Who is the primary buyer and day-to-day creative user?
- Which campaign and visual-production scenarios matter most?
- Which parts of the existing workflow require repeated interpretation of brand guidelines?
- Which channel-specific visual variations create the most manual effort?
- What would make reusable brand context meaningfully useful across campaigns?

## Brand context and asset rights

- What brand information should be reusable across creative work?
- Which guidelines, visual assets, and campaign references may be supplied?
- Who owns each asset, and what rights exist to use, edit, transform, or redistribute it?
- Which brand elements are mandatory, optional, or restricted?
- How are brand-context updates reviewed and kept current?
- What access boundaries apply across brands, customers, and workspaces?

## Campaign concepts and channel assets

- Which campaign brief information is needed to develop a useful visual direction?
- Which communication channels, output formats, and dimensions matter first?
- What makes an output sufficiently editable for the intended creative workflow?
- Which export formats and downstream design tools need to be considered?
- How should variations remain consistent while allowing channel-specific adaptation?
- What should happen when a requested format or requirement is unsupported?

## Localization and right-to-left requirements

- Which languages, markets, and writing systems are in scope?
- What right-to-left layout and text-rendering requirements need explicit validation?
- How should typography, mixed-direction text, text expansion, and local visual conventions be evaluated?
- Which channel formats or creative conventions differ by market?
- What evidence is needed before claiming support for a specific language or localization requirement?

## Review, quality, and compliance

- Who reviews and approves campaign concepts and channel assets?
- What criteria define consistency with the supplied brand guidelines?
- How should unsupported, conflicting, or incomplete brand requirements be surfaced?
- What intellectual-property, advertising, accessibility, and jurisdiction-specific checks are relevant?
- How are rejected or corrected assets recorded and used to improve evaluation?
- What evidence is needed before claiming output quality or brand compliance?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative brand context and campaign requirements, the described experience should produce the intended visual concept and editable asset output.
2. Outputs should be traceable to the supplied brand guidance, campaign brief, and relevant source assets.
3. Missing, malformed, unauthorized, or conflicting brand context should be surfaced rather than silently replaced with fabricated assumptions.
4. Asset permissions and customer boundaries should be respected, and sensitive changes should be reviewable.
5. Channel-specific and localized variations should be evaluated against explicit format and localization criteria.
6. Human review should remain available for brand approval and consequential publishing or advertising decisions.

## Evidence required before claims are made

Do not claim brand compliance, legal or advertising compliance, production-ready export, support for a specific language or right-to-left layout, or improved campaign outcomes without evidence appropriate to the exact claim and context.

Useful evidence may eventually include representative brand kits, campaign briefs, expected visual examples, channel-format checks, editable-file review, localization fixtures, asset-rights tests, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose a technology stack, visual-generation model, editing engine, asset library, brand-context data model, editable file format, channel integration, localization provider, database, API, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, asset rights, creative workflows, localization requirements, and measurable evidence rather than being inferred from this discovery note.
