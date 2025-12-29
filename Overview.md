# Artificial Polyglot (Arti)

## Description

The Arti program was developed for QA to ensure the correctness of Bible audio files for small population languages.  It uses ASR (Automatic Speech Recognition) and comparison of the audio transcript to the original text to produce a report that human analysts use to find errors in the audio.  The report greatly reduces QA time by directing the analysts to probable errors.

## Current Approaches

### Multi-lingual Models

Existing multilingual models, such as Whisper, MMS, and OMNI would seem to be ideally suited to this task, except that the New Testament is usually the first audio produced in any small population language.  So, that when intending to QA a New Testament, it would be rare that the model has already been trained in that language.  In a recently seen sample of audios to QA, about 1 in 10 were languages in which MMS had been trained.

When trying to process a language in which a model has not been trained, one alternative is to identify a closely related language and do ASR in that language.  Arti uses a database provided by glottolog to identify closely related languages that are supported.  Surprisingly, doing ASR on a related language produces a usable comparison, but the comparison to the original text contains many more extraneous errors.

### Training for QA

When the MMS model was trained, they kept some books of the New Testament (John and Romans, I think) out of the training set, and used them for validation.  Then they tuned their model to produce the best results possible when doing ASR of John and Romans.  This is the standard procedure.

But when training for the purpose of QA, we are doing training and ASR on the exact same data.  We do not need to develop a generalized model like MMS.  Instead, we can train the model with all of the data, and do ASR on the same data.  In AI terminology, we can have the model memorize the data.

Using this method of model design and tuning, it has been possible to produce results that have 1/4 as many inserted and deleted characters as was produced by the MMS model.  And when comparing a model trained in this way, with using ASR on a related language, the training can produce results with 1/10 as many inserted and deleted characters.

### Filtering Training Data

When training for QA, especially when using the approach described above, there is a risk that the model will "memorize" the errors, and hence reproduce the errors when doing ASR.  Fortunately, the forced alignment methods in torch provide, not only timestamps, but they also produce a score, that is roughly a probability that the sound in the audio is correct.  We can filter out of training those verses that contain probable errors based on these scores, and based on periods of silence in timestamps that can indicate the presence of words added in the audio.

### Zero Shot

When there is extensive text for a language, but limited audio, so that training is not possible, "zero shot" solutions have been used where a language model that knows what words exist in the language and limit the responses to those words.  This solution cannot produce results comparable to a model trained in the language.  But, it might be useful at the beginning of audio production when very few chapters have been produced.

## Future Enhancements

### Raw model development

Preliminary results for training a raw untrained Wav2Vec2CTC model has produced promising results that appear to be better than MMS adapter training.  It seems very possible that a model trained in just one language will perform better than a model trained in many languages.

### Word Samples

Analysts who use the reports coming out of Arti have commented seeing "hallucinations" where words that are not in the audio or text appear in the ASR transcript.  It seems likely that this is caused by the model learning word order, and including extra words that are commonly together, such as adding the word "peace" after "grace".  To develop a model that is more focused on learning only the sounds of phenoms, it is possible to develop a model using each word as a sample, rather than verses.  This might solve the hallucination problem.

### Decoding

The models used so far mostly use a "greedy decoder", meaning they output the highest probability result for each word.  An alternative approach would be to write a decoder that outputs the probability that the expected word is correct in the audio.
