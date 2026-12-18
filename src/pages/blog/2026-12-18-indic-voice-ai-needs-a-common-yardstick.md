---
templateKey: blog-post
title: Indic Voice AI Needs a Common Yardstick
author: Manish Chavan
projectId: AI Powered Odisha
authorImage: /img/manish-chavan-1-.jpg
date: 2026-12-18T07:14:23.252Z
description: Drawing on Odisha’s experience, this article explores the need for
  standardised, independent benchmarks to evaluate AI voice agents and enable
  objective, evidence-based government procurement.
featuredimage: /img/blog-feature-28-.png
---
India now builds AI models that can talk to citizens in their own languages. It still has no fair way to choose between them.

On 26th November 2026, at Bharat Mandapam in New Delhi, MeitY Secretary S Krishnan [launched a language model and a text-to-speech model](https://pib.gov.in/PressReleasePage.aspx?PRID=2341725), both trained from scratch in India by one of the first four teams backed by the IndiaAI Mission. It was the second such event that month. Three weeks earlier, two other teams had [unveiled three models](https://swarajyamag.com/amp/story/tech%2Findiaai-mission-unveils-three-indigenous-ai-models-as-soket-launches-eka-1-and-zenteiq-releases-dhr-2b-and-5b) in the capital.

Launches like these have started to feel routine. BHASHINI, the government's language platform, already [handles over 24 million AI inferences a day](https://pib.gov.in/PressReleasePage.aspx?PRID=2341811) across more than 800 government websites.

In Odisha, where we work with the state government on the Odisha AI Mission, all this progress arrives as a much narrower question. Departments here are beginning to procure AI voice agents: software that phones a citizen, asks whether a scheme payment arrived or answers an admissions query, and records what was said. Nobody asks any more whether an Indian model can speak Odia. They ask which one should get the contract.

That turns out to be surprisingly hard to answer.

## Everyone wins their own test

A vendor evaluation for a voice agent usually goes something like this. Several companies present. One quotes a word error rate. Another plays a recording of its voice reading out a scheme announcement. A third runs a live demo call, which goes well, because demos usually do.

Word error rate is the standard score for speech recognition: out of every hundred words a person says, how many the machine gets wrong. It is a useful number. On its own, it means very little, because it depends on what was said, by whom and where. A model tested on clean sentences read aloud in a quiet room will look far better than the same model on a crackling call from a village market. One benchmark of regional accents found recognition [degrading by 15 to 30%](https://arxiv.org/html/2608.18117) within Hindi alone.

Each vendor's number comes from its own test set. We rarely know what audio was in it, and nobody outside the company has run it. When our team has had to compare voice agents, we have ended up writing our own test calls and checklists. Did the agent hear the caller through background noise? Did it stop talking when interrupted? Did it record the answer correctly? A department elsewhere doing the same exercise would build a different list, and the results could never be compared.

Then comes the listening. The committee hears sample calls and forms a view on whether the voice sounds natural and the bot understood. Two people in the same room can hear the same call differently, and there is no shared rubric to settle it.

Listening is also less reliable than it feels. This year, researchers at IIT Jodhpur and the EkStep Foundation tested ten open-source speech models across 22 Indian languages. The voices that [scored highest for naturalness were not the easiest to understand](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf). A voice can charm a committee and still stumble over the name of the scheme it is calling about.

None of this involves bad faith. Every vendor is answering a reasonable question. They just aren't answering the same one.

We are not the only ones to notice. In February, a report on India's voice technology ecosystem, steered by BHASHINI and Germany's GIZ, concluded that without standard evaluation datasets, ["government departments lack objective procurement criteria."](https://www.medianama.com/2026/02/223-bhashini-voice-ai-stack-voicera-ai-impact-summit-policy-recommendations/)

## Not short of data

When we started looking into this, our hypothesis was simple: India has no standard dataset to test these models on. That turned out to be only half right.

India has some of the most careful speech data built for any group of under-served languages. AI4Bharat, a research lab at IIT Madras, released [Kathbath](https://github.com/AI4Bharat/IndicSUPERB) in 2022: 1,684 hours of labelled speech in 12 languages, Odia among them. A later dataset, [IndicVoices](https://github.com/AI4Bharat/IndicVoices), covers all 22 scheduled languages with about 12,000 hours of audio from 208 districts. Most of it is people speaking freely or in conversation, not reading from a script.

This year added more. One AI4Bharat project had over 1,900 native speakers [listen to synthetic voices in pairs and pick the better one](https://huggingface.co/datasets/ai4bharat/SpeechArenaBench), more than 1,20,000 times, across 10 languages including Odia. Another team built [IndicFDB](https://arxiv.org/abs/2609.31967), which tests something demos rarely show: whether a voice agent knows when to stop talking. Across 12,350 samples in 10 languages, it found that commercial voice agents were either quick to respond or good at waiting out a caller's pause, never both.

The most ambitious effort arrived in August this year. AI4Bharat and an industry partner launched [Voice of India](https://analyticsindiamag.com/ai-news/ai4bharat-josh-talks-ai-design-real-world-multimodal-ai-evaluation-platform), an independent platform that tests speech recognition, synthetic voices and complete voice agents, and checks how they hold up after deployment. Its speech recognition benchmark alone covers [15 languages and more than 35,000 speakers](https://cxotoday.com/media-coverage/global-speech-ai-struggles-to-understand-india-new-national-benchmark-voice-of-india-reveals/), Odia included.

The raw material, in other words, already exists.

![Audio collection to train AI ](/img/gemini_generated_image_46ef94d65d9ed50c.png "Audio collection to train AI ")

*I﻿mage 1: Audio collected from calls to citizens can be used to train AI but consent has to be taken.*

## The test nobody has written into a tender

The trouble is the last step. A department doesn't buy a word error rate. It buys a completed call. Suppose a woman tells a feedback bot, in Odia, "I got the money, but three months late." She has given two answers: the benefit arrived, and it was delayed. The transcript can be perfect while the system records only the first. A speech recognition benchmark would score that call as a success.

And it needs a referee. A published test set can be trained on, and a model that has seen the questions will ace the exam. Procurement needs a hidden test set, refreshed regularly and held by someone with no stake in who wins.

A July position paper on Indian AI leaderboards, by researchers from IIT Kharagpur and Nasscom, summed it up in one line: ["The gap is institutional, not technical."](https://arxiv.org/html/2608.18117)

That is where our hypothesis landed, narrower and more useful than where it began. India is not short of speech data. It is short of a common, independent test for complete voice agents, doing real government work over real phone lines, that procurement can rely on.

## What a fair test would check

Start with the job, not the model. For a feedback call, the questions are plain and simple. Did the call finish? Was each answer recorded correctly? How long did the citizen wait after speaking before the agent replied? Did it stop when she interrupted? When she asked something off-script, did it admit it didn't know, or make something up? And what did each completed call cost?

The familiar metrics still matter underneath. Word and character error rates show whether the agent heard correctly. The time to the first word of its reply shows whether the conversation will feel natural. Native-speaker ratings show whether the voice is acceptable. The difference is that every vendor is scored on the same calls, under the same rules.

Human judgement stays, but it gets a rubric. Native speakers rate calls blind, two vendors at a time, without knowing which is which. The aim is to make listening repeatable, not to remove the listener.

Two more rules keep it fair. The weights should follow the use case: a survey bot should be judged mostly on whether it captured answers correctly, a helpline on whether its answers were right. And the test should cover the whole system, because a voice agent is several models, a knowledge base and a phone line working together, and a failure can sit in any of them.

Any citizen audio used to build the test has to be collected with consent and stripped of identifying details.

## Who keeps score

The BHASHINI-steered report already sketches who should do what. A national body [sets the standard and convenes](https://www.bmz-digital.global/wp-content/uploads/2026/02/Building-an-Open-and-Responsible-Voice-Technology-Ecosystem.pdf), while states build evaluation sets for their own languages and priority uses. That split makes sense in a country where even a single Odia test would need to reflect how differently people speak in Sambalpur, Koraput and Cuttack.

The national pieces exist. AIKosh, the IndiaAI Mission's dataset platform, already [lists IndicVoices](https://aikosh.indiaai.gov.in/home/datasets/details/indicvoices.html) and hosts BHASHINI's datasets. A hidden national test set could sit alongside them. In a February column for Forbes, Janakiram MSV suggested MeitY could [require standardised benchmark results before empanelling AI vendors](https://www.forbes.com/sites/janakirammsv/2026/02/25/indias-ai-sovereignty-needs-a-scoreboard-not-just-a-model/), much as it already certifies cloud providers on security.

Odisha is well placed to go first, because its pilots already produce the raw material in terms of calls, in everyday Odia, about citizen facing schemes and services. A first version could be small. Pick one use case, such as scheme feedback calls. Build a test set from consented, anonymised pilot audio. Run every shortlisted vendor through it before an award, and write a minimum score into the next tender. Then share the method through AIKosh, so the next state does not have to start from zero.

There will be more launches. Each new model will arrive with its own numbers, from its own test. Until someone writes a common one, departments will keep choosing on the strength of the pitch rather than the strength of the model.



## Sources

1. PIB (26 November 2026). [IndiaAI Mission-supported foundation models launched](https://pib.gov.in/PressReleasePage.aspx?PRID=2341725).
2. Swarajya (4 November 2026). [IndiaAI Mission unveils three indigenous AI models](https://swarajyamag.com/amp/story/tech%2Findiaai-mission-unveils-three-indigenous-ai-models-as-soket-launches-eka-1-and-zenteiq-releases-dhr-2b-and-5b).
3. PIB (26 November 2026). [BHASHINI integration with SAMAVESH](https://pib.gov.in/PressReleasePage.aspx?PRID=2341811).
4. Banerjee and Saha (2026). [Position: AI Leaderboards Are Underserving the Global South: A Case Study from India](https://arxiv.org/html/2608.18117).
5. Dutta et al. (Interspeech 2026). [Spashta Audio-Bench: Unified ASR and TTS Evaluation Framework across Indian Languages](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf).
6. MediaNama (February 2026). [BHASHINI launches voice AI stack, recommends speech datasets as public goods](https://www.medianama.com/2026/02/223-bhashini-voice-ai-stack-voicera-ai-impact-summit-policy-recommendations/).



<!--EndFragment-->