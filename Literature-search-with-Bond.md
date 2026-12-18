# Literature Search with Bond

I used [Valency MCP Bond](https://blog.valency.io/posts/bond-ga/) to look for SEM methods that estimate focus and stigmation from a pair of images. The search surfaced [Binding's MAPFoSt](https://pubmed.ncbi.nlm.nih.gov/23380003/) and [DeepFocus](https://doi.org/10.1038/s41467-024-45042-3). I checked the MAPFoSt paper record in two clients. A related search turned up [Berkels et al. on scan registration](https://doi.org/10.1016/j.ultramic.2013.11.007).

Reading MAPFoSt gave me a concrete question to test: does aligning the two frames of an image pair before fitting make the estimate better? The [Image Registration Pilot](Image-registration-pilot) has that test and its results. DeepFocus led to a separate test with external training data, described in [Image Transfer Experiments](Image-transfer-experiments).

Paper retrieval worked through Bond even though the separate Hub collection lookup failed. Bond was only part of the research. Running the controller uses the frozen model, measured image features, and scan rules.

Full citations for these papers are on the [References](References) page.
