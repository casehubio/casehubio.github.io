---
layout: post
title: "Half the Goals in a Log File"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [goals, reflection, parsing, real-model, fix]
---

# Half the Goals in a Log File

The probe was built to ask whether a model acts on a character's needs. Along the way it answered a question nobody had asked: when the model is asked to form goals, does the pipeline hear the answer?

About half the time, with this model, it did not.

## What was seen

Forty times the production goal-forming call went to a real model. Nineteen replies came back wrapped in a Markdown code fence, three backticks and the word `json`, the way models like to present such things. The content inside was fine.

The parser handed the whole reply to a JSON reader. A backtick is not JSON. The reader threw, the strategy caught it, wrote a warning, and returned no goals. Nothing failed. A character would simply have formed goals on some ticks and not on others, for no reason anyone could see from outside.

Scripted tests never caught it, because a scripted model returns exactly what the test author typed.

## The fix

Claude and I wrote the tests first: a fenced reply, and a reply with a sentence before and after the list. Both failed against the shipped code. Then a small helper that takes a reply from its first opening bracket to its last closing one, and the parser reads through it.

Most of the pipeline's other parsers already did something like this, each in its own way. One did not. The reflection synthesiser, which turns a character's experiences into lessons, had the same line and the same silent loss. It got the same tests and the same fix.

A third parser with the defect sits in code another session is working on. It is named in the write-up and left alone.

## What it says about the method

Three weeks of scripted runs established a great deal about what the pipeline computes. They could not establish this. It took four hundred cheap calls to a real model to find that a working part was being switched off at random by punctuation.

The probe's own questions mostly came back unanswered. This came back answered, and fixed the same day.

## Standing

One defect fixed in two places, with tests seen failing first. All suites green. One more instance named and left for its owner. The saved replies were re-read with the same rule by script, and all forty parse; that check was not made through the Java parser itself. A second probe protocol is next.
