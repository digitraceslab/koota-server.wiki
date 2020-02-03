This page explains the basics of making web surveys in the Koota platform.

What is a survey?  First, there is a device class which holds the survey question.  Each user can add one of these to their list of devices.  Then, there is a URL which one can go to to answer the questions.  Data is stored within koota, and can be downloaded via the normal converter system.  Anyone with the URL can send data in, but you must be authenticated and have permissions to get data out.

These days, surveys can be configured with a [yaml](https://en.wikipedia.org/wiki/YAML) formatted text file.  Do your best to make something, and send it to the server admin to add it in.  There are various [online validation sites](https://codebeautify.org/yaml-validator/).

## Syntax example

You can download another example from [the koota-server git repo](https://github.com/CxAalto/koota-server/blob/master/kdata/examples/survey_questions.yaml).

```yaml
title: Title of Survey
#require_all: True    # if true, require all questions to be answered
questions:
  - choice: This is the question title.  A choice lets you select one of the choices.
    id: test_01
    answers: [A, B, C]
  - choice: This is the question title.  Same as above, but in long form.
    id: test_02
    answers:
      - A
      - B
      - C
  - checkboxes: Similar to choice, but you can select multiple.
    id: test_03
    answers: [A, B, C]
  - time: A single time of day
    id: test_04
  - text: A free-form text input
    id: test_05

# You can also make sections and instructions.  This doesn't affect the data in any way.
  - section: Section B
    id: test_06
  - instructions: blah
    id: test_07
  - integer: An integer
    id: test_08
  - numeric: A floating point number
    id: test_09
  - bool: A true/false checkbox (boolean)
    id: test_10
  - likert: A likert scale (1,2,3,4,5 slider)
    id: test_11
    max: 5
    max_label: very good
    min_label: very bad
```

## Detailed syntax
The YAML document can have the following structure.  This isn't a strict definition and doesn't explain YAML, see and copy the above example instead.
```yaml
title: [The title]                 # required
requireall:  "true"/"false"        # optional, defaults to not required
questions:  [list of questions]    # required.
```

From the example, note how you make a list of mappings for the questions, which each question having a `-` starting it and proper indention.  Each question consists of:
```yaml
[type]: [description text]         # required
id: [question_id]                  # required, the question ID.
required: "true"/"false"           # optional
[extra_keys]: [extra_value]        # certain question types have extradata
answers:                           # Only for questions where you choose an answer
  - answer 1
  - answer 2
```

## Types of questions

Most question types depend on using a browser that supports certain widgets.

* `text`: free form text input.
* `section`: doesn't ask a question, but puts a heading in this spot.
* `instructions`: doesn't ask a question, but puts some text in this spot, outside of any question.
* `choice`: Choose among various answers.  Uses radio buttons.  extra_keys: `answers`, which must be a list.
* `checkboxes`: Like `choice`, but uses checkboxes so that one can select multiple answers.
* `numeric`: floating point number.
* `integer`: an integer.
* `bool`: a single true/false checkbox.
* `time`: a time of day (note it's not a duration, but sometimes used as that).
* `date`: a calendar date.
* `scale`: slider where the user can select an arbitrary value.  extra_keys: `min`: int, value at left side; `max`: int, value at right side, `step`: int, step size, default 1
* `likert`: a Likert question (1,2,3,4,5).  extra_keys: `max`: int, max value, `min`: int, min value, `min_label`: label for the left side of scale, `min_label`: label for right side of scale.
* [`likertslider`: same as `likert` but uses a slider, instead of radio buttons.]

## Notes and recommendations

For question IDs, prefix them all with the same thing, as in `test_` in the example above.  Make sure they will sort to a useful order.  These are used as permanent IDs in case you change the question text or reorder them - think carefully here!

When answers are downloaded through koota, they are in "long" format, not "wide" format.  It'll be obvious when you see it.

This format is designed to be roughly compatible with our custom Aware ESM yaml format (that isn't documented yet).  But, this isn't well tested and there are probably incompatibilities still (because it's not fully developed yet).
