Source: https://github.com/tonyrla/DefuseZip/tree/main/tests/example_zips

**DO THIS IN DOCKER ONLY!**

Easiest way to do this, from project root:

## 1. Go to Docker shell:

```shell
make shell
```

## 2. Download the harmful ZIP files:

```shell
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/big_zipbomb.zip
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/huge_zipbomb.zip
curl -kLO https://github.com/tonyrla/DefuseZip/raw/refs/heads/main/tests/example_zips/zblg_BAMSOFTWARE.zip
```

## 3. Run Python

```shell
uv run python
```

## 4. Extract using safezip:

```python
from safezip import safe_extract

safe_extract("/app/big_zipbomb.zip", "/app/output", recursive=True)
safe_extract("/app/huge_zipbomb.zip", "/app/output", recursive=True)
safe_extract("/app/zblg_BAMSOFTWARE.zip", "/app/output", recursive=True)
```

## 5. Output:

**big_zipbomb.zip:**

```
>>> from safezip import safe_extract
>>> safe_extract("/app/big_zipbomb.zip", "/app/output", recursive=True)
Traceback (most recent call last):
  File "<python-input-1>", line 1, in <module>
    safe_extract("/app/big_zipbomb.zip", "/app/output", recursive=True)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 475, in safe_extract
    zf.extractall(destination)
    ~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 376, in _extract_one
    nested_zf.extractall(nested_dest, pwd=pwd)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 349, in _extract_one
    stream_extract_member(
    ~~~~~~~~~~~~~~~~~~~~~^
        self._zf,
        ^^^^^^^^^
    ...<7 lines>...
        pwd=pwd,
        ^^^^^^^^
    )
    ^
  File "/app/src/safezip/_streamer.py", line 128, in stream_extract_member
    raise CompressionRatioError(
    ...<2 lines>...
    )
safezip._exceptions.CompressionRatioError: Cumulative compression ratio 550.7:1 exceeds max_total_ratio=200.0:1.
```

**huge_zipbomb.zip:**

```
>>> safe_extract("/app/huge_zipbomb.zip", "/app/output", recursive=True)
Traceback (most recent call last):
  File "<python-input-2>", line 1, in <module>
    safe_extract("/app/huge_zipbomb.zip", "/app/output", recursive=True)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 475, in safe_extract
    zf.extractall(destination)
    ~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 376, in _extract_one
    nested_zf.extractall(nested_dest, pwd=pwd)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 376, in _extract_one
    nested_zf.extractall(nested_dest, pwd=pwd)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 376, in _extract_one
    nested_zf.extractall(nested_dest, pwd=pwd)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 279, in extractall
    self._extract_one(info, base, counters, effective_pwd)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 362, in _extract_one
    with SafeZipFile(
         ~~~~~~~~~~~^
        tmp,
        ^^^^
    ...<10 lines>...
        _nesting_depth=self._nesting_depth + 1,
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    ) as nested_zf:
    ^
  File "/app/src/safezip/_core.py", line 167, in __init__
    raise NestingDepthError(
    ...<2 lines>...
    )
safezip._exceptions.NestingDepthError: Nested archive depth 4 exceeds max_nesting_depth=3.
```

**zblg_BAMSOFTWARE.zip:**

```
>>> safe_extract("/app/zblg_BAMSOFTWARE.zip", "/app/output", recursive=True)
Traceback (most recent call last):
  File "<python-input-3>", line 1, in <module>
    safe_extract("/app/zblg_BAMSOFTWARE.zip", "/app/output", recursive=True)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 474, in safe_extract
    with SafeZipFile(archive, **kwargs) as zf:
         ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_core.py", line 179, in __init__
    validate_archive(self._zf, self._max_files, self._max_file_size)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/app/src/safezip/_guard.py", line 149, in validate_archive
    raise FileCountExceededError(
    ...<2 lines>...
    )
safezip._exceptions.FileCountExceededError: Archive contains 65,534 entries, which exceeds the limit of 10,000.
```