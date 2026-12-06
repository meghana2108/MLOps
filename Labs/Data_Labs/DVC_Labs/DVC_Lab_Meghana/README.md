# DVC Lab — Meghana

Data versioning with DVC on the CC_GENERAL credit card dataset (Kaggle).

## Changes from the original lab
1. **Local remote instead of Google Cloud Storage:** used `dvc remote add -d localremote $HOME/dvc-storage` instead of a GCS bucket, so no GCP account or service-account key is needed. All other DVC steps are the same.
2. **Installed plain `dvc`** instead of `dvc[gs]`, since there's no GCS remote.
3. **`dvc init --subdir`:** the lab folder lives inside the larger MLOps Git repo, so DVC is initialized just for this subfolder.
4. **`.gitignore` exceptions:** the repo's root `.gitignore` ignores `.dvc` and `*.dvc`, which blocked DVC. Added `!.dvc` and `!*.dvc` in this folder's `.gitignore` so Git tracks DVC's files here.
5. **Version 2 is a real cleaning step:** removed rows with missing values instead of just replacing the file.

## Dataset versions
| Version | Change | Rows (excl. header) | MD5 hash | Git commit |
|---|---|---|---|---|
| v1 | Original data | 8950 | `c9b0bb7fc9e241b81da92c3528103664` | `a87a7c0` |
| v2 | Removed 314 rows with missing values | 8636 | `c4fad64e6f3a08e18d359118cd437d91` | `792140c` |

The hash changed when the data changed, and each version is stored separately in the DVC remote under its hash.

## Steps
```bash
# setup
python3 -m venv ~/dvc-venv && source ~/dvc-venv/bin/activate
pip install dvc
dvc init --subdir
dvc remote add -d localremote $HOME/dvc-storage

# v1
dvc add data/CC_GENERAL.csv
git add . && git commit -m "v1"
dvc push

# v2: drop rows with missing values
grep -v -e ',,' -e ',$' data/CC_GENERAL.csv > data/tmp.csv && mv data/tmp.csv data/CC_GENERAL.csv
dvc add data/CC_GENERAL.csv
git add data/CC_GENERAL.csv.dvc && git commit -m "v2"
dvc push
```

## Reverting between versions
```bash
# back to v1 (8951 lines incl. header)
git checkout a87a7c0 -- data/CC_GENERAL.csv.dvc
dvc checkout

# forward to v2 (8637 lines incl. header)
git checkout HEAD -- data/CC_GENERAL.csv.dvc
dvc checkout
```
Both worked: `wc -l` showed 8951 after going back and 8637 after returning.

## Note
The CSV itself is not in Git — only the small `.dvc` file with its hash. The data lives in the DVC remote.
