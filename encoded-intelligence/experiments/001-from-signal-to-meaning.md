# Experiment 001 — From Signal to Meaning

**Research lead:** Adekemi Sijuwade-Ukadike  
**Created:** December 15, 2026  
**Status:** Draft computational pilot protocol; no results collected or reported.  
**Objective:** Verify whether a learned signal conveys task-relevant information to a receiving agent and assess how to translate observed behavior into accessible representations.

## Question and hypotheses

Can a sender and receiver learn a task-specific protocol, and can a human-facing translation make its tested function inspectable?

- H1: A learned communication channel improves receiver task accuracy over a no-channel baseline under matched conditions.
- H2: Intervening on a meaningful message while holding the task and observations fixed changes receiver behavior more than an appropriately matched control.
- H3 (later study): An accessible representation of the same evidence can preserve task-relevant information and support interpretation and challenge across different access requirements.

H1/H2 form the computational pilot. H3 needs ethically reviewed human research; it is not tested by this pilot.

## Task

Construct a minimal reference game with two trainable agents and a small discrete object space: four objects distinguished by two independently varied features (shape and texture/pattern). Sample targets uniformly. The sender observes the target; the receiver observes the candidate set but not which is correct. The sender produces one symbol from a four-symbol vocabulary. The receiver selects an object. The reward is one for correct and zero for incorrect. Candidate order is randomized independently so position does not reveal the target.

Four equally likely target classes give a chance baseline of 25% under this setup.

Use arbitrary synthetic symbolic IDs; do not use Ifá sacred signs or verses.

## Conditions and controls

| Condition | Channel | Purpose |
|---|---|---|
| No channel | Receiver gets a constant dummy symbol | Estimate performance without target information |
| Fixed code | Human-defined one-to-one symbol-to-target code with documented mapping | Establish an interpretable reference |
| Learned code | Sender/receiver jointly learn arbitrary symbolic convention with a specified training algorithm | Study learned task-specific signals |
| Message intervention | Freeze learned parameters; substitute, shuffle or mask messages on matched test episodes | Test causal influence and sensitivity |

The fixed and learned conditions need comparable receiver capacity, episode budget and train/test sampling. Document any unavoidable differences. Define sampling, seeds, optimizer, training budget, test episode count and statistical method before confirmatory runs. A development pilot may refine them; label it exploratory.

## Data and analysis

Record per episode: experiment version, condition, seed, episode index, target ID, candidate order, transmitted symbol, intervention type, receiver output and reward. Never label an observed symbol with a human meaning unless the proposed label, supporting observations and counterexamples are inspectable.

Report:

- Task accuracy and chance-relative improvement.
- Message distribution and target–message contingency table.
- Mutual information between target and transmitted symbol (as association, not a proof of causation).
- Paired changes in receiver output/accuracy under message intervention.
- Across-seed variation, limitations, failures and relevant baseline comparisons.

Compare mappings across independent seeds after accounting for arbitrary symbol permutations. A single successful run is not evidence that the same convention transfers to new agents. A separate later experiment can test generalization to unfamiliar feature combinations and new partners.

## Accessibility-first evidence outputs

Build translations from the same source log:

1. Plain-language observation, with explicit distinction between observations and inferred labels.
2. Semantic table containing the source target, symbol, receiver decision and reward.
3. Labeled p5.js/HTML visualization with adjacent text equivalent and non-color-only encodings.
4. Optional sonification with a text/transcript equivalent; optional tactile/haptic representation with a documented mapping.

All web interaction must support keyboard access, visible focus, predictable ordering and the applicable WCAG 2.2 and project WCAG 2+ checks. Review with screen-reader and other assistive-technology workflows. Avoid claiming equivalence of sound, text or tactile information until evaluated.

## Pilot gate and next step

Proceed to the first computational pilot after fixing the code implementation and experimental configuration. Publish the repository commit, machine-readable configuration and evaluation code with the results. Freeze and register a confirmatory protocol following exploratory development. Do not recruit human participants until appropriate ethics and consent procedures are established.

No empirical findings are present in this version.
