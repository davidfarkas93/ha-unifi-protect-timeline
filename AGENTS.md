# UniFi Protect Timeline

Edit the backend integration under `custom_components/unifiprotect_timeline/`. Preserve the timeline sensor contract and authentication on snapshots and recordings. Use synthetic events and mocked media responses. Never fetch live footage or commit camera URLs, identifiers or tokens.

Use Python 3.13 in a fresh virtual environment. From the repository root run

```sh
python -m pip install -e '.[test]'
ruff check .
python -m pytest -q
```

Check HACS and Hassfest results on GitHub. Keep Home Assistant installation, device access and release tags separate from source checks. Verify the manifest version and packaged domain before an approved release.
