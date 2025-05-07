## Branches

Always create a new branch when working on a new feature or fix.

Branch names are always formatted the following: `prefix/branch-name`.

Never use capital letters in branch names.

### Prefixes
| Prefix | Description |
| ----------- | ----------- |
| feature | Used when making new features |
| fix | Used when fixing bugs |
| hotfix | Used when just editing a few values |
| test | Used when testing. This branch will not be merged |
| art | Used when making art. This branch will be merged |

## Agreements

List of agreements:
* We work on seperate branches.
* The dev lead checks on all conventions in general and on script logic before it is merged.
* The art lead checks if all art follows the styleguide before it is merged.
* The art lead checks if all assets follow the asset naming convention before it is merged.
* The feature or fix should be tested by the pull request author and someone else before it is merged.
* The latest version of the develop branch should be merged in the feature or fix branch before it is merged.