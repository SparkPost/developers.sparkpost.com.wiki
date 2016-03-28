# How to add an FAQ to the [FAQs page](https://developers.sparkpost.com/faqs/)

Please follow the instructions on the [README.md](https://github.com/SparkPost/sparkpost.github.io/blob/develop/README.md) to set up your local environment and submit your PR. If you haven't set up a contributor file, please do so [here](https://github.com/SparkPost/sparkpost.github.io/wiki/Creating-a-Contributor-Page).

1. Create a new `*.md` (markdown) file in the `/_faqs` folder. The name of the file will become part of the url. We recommend using a shortened version of the question with `_` in place of spaces. Ex: `why_is_the_sky_blue.md`
2. Open your new markdown file and add the following yaml to the top and update for your question:

    ```
    ---
    question: {Your Question Here}
    author: {Your author ID}
    category: {Questions Category}
    ---
    ```

3. Below this you can add the answer for your question. Feel free to format it using [Github Markdown](https://guides.github.com/features/mastering-markdown/) which includes adding links and images.
4. Preview your new FAQ locally and submit your PR when ready.