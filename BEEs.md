## [Notes on deploying a Terra UI branch to a BEE](https://broadworkbench.atlassian.net/wiki/spaces/WOR/pages/2592112655/Notes+on+deploying+a+Terra+UI+branch+to+a+BEE)

## Pointing a local dev server at a BEE

1. Download config from BEE
   ```
   curl https://terra.mybee.bee.envs-terra.bio/config.json > config/mybee.json
   ```
2. Link BEE config
   ```
   ln -sf ../config/mybee.json public/config.json
   ```
3. Start dev server
   ```
   yarn start
   ```