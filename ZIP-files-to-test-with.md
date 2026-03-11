Source: https://github.com/tonyrla/DefuseZip/tree/main/tests/example_zips

**DO THIS IN DOCKER ONLY!**

```shell
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/big_zipbomb.zip
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/huge_zipbomb.zip
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/zblg_BAMSOFTWARE.zip
```

```python
from safezip import safe_extract

safe_extract("/app/big_zipbomb.zip", "/app/output", recursive=True)
safe_extract("/app/huge_zipbomb.zip", "/app/output", recursive=True)
safe_extract("/app/zblg_BAMSOFTWARE.zip", "/app/output", recursive=True)
```