This is a proposal for some ways to make more effective use of the 
Github issue tracker. It is current as of 2015/05/17.

# Labels

## Current labels

Right now we have a lot of labels. Their usage falls into a few 
categories:

1. Well-defined functions. These labels have very clearly understood,
   established usages, though in some cases the definitions aren't actually
   written down anywhere. Examples:
   * Waiting on reviewer
   * Waiting on submitter
   * Waiting on +2
   * Do not merge yet
2. Things we don't really use at all:
   * Waiting on other change
   * Waiting on deployment tests 
   * wontfix
   * duplicate
3. Simple adjectives; no strong usage implications, just descriptors:
   * Reliability
   * bug
   * cleanup
   * documentation
   * enhancement
   * security
4. Like (3), but with more implications about workflow. We haven't really
   pinned down what those implications *are*, however:
   * Nice to have
   * Long-term
5. Labels which are probably intended to be in category (1), but whose usage
   has not been fully agreed upon:
   * easy
   * Needs architecture discussion
   * discuss first

## Problems

1. Issues are frequently opened which describe a solution that doesn't have
   broader developer buy-in, and it's hard to tell whether this is the case
   (often we've discussed things in person, but not always).
2. At present, the `easy` label does the polar opposite of what it's supposed
   to do. In theory, a label like this would identify clearly-defined tasks
   which a new developer could just pick up and solve. In reality, many
   (most?) of the issues with this label are plagued by problem (1), and
   others, while well-defined, have substantial dependencies impeding their
   readiness. The net effect of this is to make finding appropriate tasks for
   newcomers unnecessarily difficult.

## Suggestions

* both `discuss first` and `Needs architecture discussion` are intended to at
  least partially address problem (1). We should have *one* label for this use
  case. It may make more sense to have an `accepted` label, which we apply only
  to things we've agreed upon, rather than applying a `discuss` label to
  everything we haven't necessarily agreed upon (i.e. everything).

* The `easy` label should never be applied to something before the new discuss
  label has been removed (or equivalent workflow has been completed), and
  should only apply to issues which involve little to no architectural design
  beyond what has been settled upon already. They should also be a small enough
  unit of work to not be overwhelming to a new developer.

* We should probably just delete category (2).

* We should define usages of the labels in category (4). Here's one proposal:
  * `Nice to have` indicates that the issue is has passed the discuss phase and
    ready to be worked on, but for whatever reason is not a priority for the
    core team. Tasks with both this label and `easy` are especially good for a
    newbie to tackle, as we won't be blocked on a devloper who's still getting
    up to speed.
  * `Long-term` probably needs to have something to do with triaging. While
     it's out of scope for this proposal, we should at some point decide how
     prevent issues from falling into a black hole. `Long-term` may have a use
     marking issues that can't realistically be solved in the near future.

* We should document the usages of category (1). These *are* well defined, but
  right now only in our heads.