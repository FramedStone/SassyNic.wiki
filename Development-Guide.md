## Prerequisites
- Basic web scraping knowledge with ```Javascript```
- Basic knowledge with ```HTML``` & ```CSS``` <i>(If you're planning to contribute on ```UI designing``` too)</i>
- Basic understanding of [Chrome API](https://developer.chrome.com/docs/extensions/reference/api?authuser=1)
- Familiar with chrome extension development --- ```manifest v3```. [Official Google Tutorial](https://developer.chrome.com/docs/extensions/mv3/getstarted/) 

<br>

## Getting Started
**Note**: This guide is based on ```Google Chrome``` workflow, so some of the steps *(especially `manifest.json` format)* may not directly apply to other browsers. Please refer to the ```respective browser's``` documentation for more information.

<br>

## Start Implementing
1. **Fork the Repository**
    - Navigate to ```SassyNic``` and ```fork``` the repository (on top right), or by using [this](https://github.com/FramedStone/SassyNic/fork)

2. **Clone the Forked Repository**
    - After ```forking``` SassyNic, it should straighta way navigate to the forked repository.
    - Clone the forked repository

    <br>
    
    ```https
        git clone https://github.com/[YOUR_GITHUB_NAME]/SassyNic.git
    ```

3. **Understand SassyNic**
    - [Extraction](https://github.com/FramedStone/SassyNic/wiki/Extraction)
    - [Pruning](https://github.com/FramedStone/SassyNic/wiki/Pruning)
    - [Displaying](https://github.com/FramedStone/SassyNic/wiki/Displaying)

4. **Understand Algorithm(s) used by SassyNic** (optional: Only if you're implementing algorithm(s) related stuffs)
    - [Backtracking](https://github.com/FramedStone/SassyNic/wiki/Backtracking)
    - [Genetic](https://github.com/FramedStone/SassyNic/wiki/Genetic) *(Only ```fitness function(s)``` are being applied)*

5. **Load, Test, Document and Create PR (Pull Request)**
    - Open Chrome browser and go to ```chrome://extensions/```
    - Enable Developer mode (toggle switch at the top right)
    - Click on ```Load unpacked``` and select the cloned repository
    - ```Test``` the implemented version
    - Make proper ```Documentation``` and create a ```Pull Request``` by following [PULL_REQUEST_TEMPLATE](https://github.com/FramedStone/SassyNic/blob/main/.github/PULL_REQUEST_TEMPLATE.md)