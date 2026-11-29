# gwatch-cuda-auto-optimization

A Runa cookbook that has a code agent optimize a GPU kernel with G-Watch within a time budget: it prepares the environment, workload and runners, then iterates profile, hypothesis, one change and verification, and writes the deliverables. It is for anyone running G-Watch's kernel optimization with an agent through rook.

## Usage

    npx cookbooks add <this repository>
    npx cookbooks check gwatch-cuda-auto-optimization

The G-Watch and xplain skills it uses are git submodules under `skills/`, pinned to the versions it was written against.
