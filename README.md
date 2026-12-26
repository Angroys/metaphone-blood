# metaphone-blood: a port of the Python library Metaphone in Blood

metaphone-blood is an independent port of part of the Python library [Metaphone](https://github.com/oubiwann/metaphone) 0.6 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: double Metaphone codes, which are the same for words that sound alike. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`doublemetaphone` and its short name `dm`, for text and UTF-8 bytes

**Limits:** The classes `DoubleMetaphone` and `Word` are not there. Accents are removed with Python's own `unicodedata`.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/metaphone-blood.git
cd metaphone-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("Metaphone")
```

## Tests

3 tests in Blood, and 4223 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 138 names and words | 0.702 | 0.196 | 3.6 times faster |
| 160 names with accents | 0.919 | 0.424 | 2.2 times faster |
| A text of 1,100 letters at once | 0.594 | 0.0168 | 35 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can metaphone-blood replace the Python library Metaphone?

Only for the part it covers: `doublemetaphone` and its short name `dm`, for text and UTF-8 bytes. The classes `DoubleMetaphone` and `Word` are not there. Accents are removed with Python's own `unicodedata`. For input it does not cover it stops with an error. You build it yourself, and importing Metaphone still loads the original.

### Is metaphone-blood faster than Metaphone?

In the main task (138 names and words) this project measured 0.702 ms for the original and 0.196 ms for the Blood version, which is 3.6 times faster. No measured task was slower.

### Does metaphone-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
