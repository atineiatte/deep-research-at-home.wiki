## Features:

* Deep research at home! It takes your research topic/question, generates a few initial queries to get the party started, uses your prompt + these initial results to develop a research outline summarizing (its understanding of) the key points of your input to be addressed, then iteratively performs searches to answer as many list items as it can before generating a summary

** It keeps track of items from its research outline as it continues, and adds[/removes, in alpha testing] research items as new ones are discovered [and existing ones are found to be irrelevant or misleading]

** You can set minimum/maximum research cycle counts, default 5/10 cycles. Depending on the topic, research will be worthwhile up to around 20 cycles, with research efficacy usually stymied first by its own tendency to make its search queries more and more specific, so try tweaking the prompt if you want to pursue many more cycles

* Behind the scenes it is semantically compressing web results in a reasonably clever way that helps hone the result summaries and maintain relevance to the original query

** You can customize chunk size (by default it breaks results into sentence-sized chunks), amount of compression (current default is 50%; at next update, will be 40%), and weighting to user query (chunks are compared not just to the rest of their document to find the most representative chunks, but also to the user's initial query)

* [in alpha testing: conduct follow-up research based on previous rounds; compares relevance of results to user follow-up query along with previous comprehensive summary]

* Option to use different (larger) model for synthesis after research cycles

** I currently recommend gemma3:12b as the research model, and gemma3:27b as the synthesis model if you can swing it. If you're running two 3090s like me (and have your output tokens limit set appropriately, at least 4096), the default research settings will typically generate a bit too much context for 4-bit gemma3:27b + 45k tokens of context to fully fit, so for most research topics I think you're better off using gemma3:12b as the synthesis model than decreasing output token limit or research cycle count to fit results with gemma3:27b. Research currently uses up to 10k tokens per result, next default setting will be 20k (you're still ultimately limited by output tokens when it comes to synthesis, but this will make the individual summaries possibly more comprehensive)

* Parses PDFs appropriately as results, up to the first 50 pages by default (needs PyPDF2 and pdfplumber)

* You will hear your GPU fans spooling up and down and get the warm fuzzies thinking about how it's really doing cool AI shit over there

* [in alpha testing: resume from failure, but I gotta be honest, I don't think this one will make it in]