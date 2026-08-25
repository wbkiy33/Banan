# LEGACY ARCHIVE INTEGRITY

**Migration date:** 2026-08-25

This registry compares the original files available in the bootstrap environment with the copies committed to `legacy/project_v2/`.

## Integrity policy

- `BYTE-IDENTICAL`: Git blob SHA in repository equals Git blob SHA computed from the original local file.
- `TEXT-COPY / NOT BYTE-IDENTICAL`: content was migrated as Markdown text, but Git blob SHA differs. Do not claim byte identity. Original checksums are retained for future exact re-import if needed.

| File | Original SHA-256 | Original Git blob SHA | Repository Git blob SHA | Status |
|---|---|---|---|---|
| `00_PROJECT_MAP.md` | `8de53f4e42c3168763ff2317e6a1b35dfb16a020c4780ba33f2bc151586b0017` | `3c14400cf352a8bb127a3a9ec44cdbb2c6e81791` | `3c14400cf352a8bb127a3a9ec44cdbb2c6e81791` | BYTE-IDENTICAL |
| `02_POLICY.md` | `befb72315ae8d6d14679b7d8dbfe796579e64b9917411d1bf55ecd2667a4a8b9` | `e83e4e8399f2dbbc1fb5bad349dffeea88bec89d` | `e83e4e8399f2dbbc1fb5bad349dffeea88bec89d` | BYTE-IDENTICAL |
| `03_PROJECT_BRIEF.md` | `48e98f2c139982ab568d42ecf83c2acf25cd0d740c0e4c9d55107029800bad47` | `0770866363bde9360976115cbe62454e7591942c` | `0770866363bde9360976115cbe62454e7591942c` | BYTE-IDENTICAL |
| `10_NANO_BANANA_MODEL_AND_PROMPTING.md` | `50d7128cb1c3dfeff055f31694ec03b2cb2e31f0c2a974140e71acc567fc4506` | `93911335cfbf67b3ac6839496afc7e68766dbd07` | `93911335cfbf67b3ac6839496afc7e68766dbd07` | BYTE-IDENTICAL |
| `11_MARKETPLACE_VISUAL_CONVERSION_FRAMEWORK.md` | `b89a8d9770b3caf87cbfcf1aee531c4823b57bb7532ec4cab815444fbaae2dd4` | `146ac14cb494dc7c2f000bdb9de917046057dd8b` | `a4a81df9aef766284e815eb1919ab37ed3f41bb8` | TEXT-COPY / NOT BYTE-IDENTICAL |
| `12_APPAREL_VISUAL_DIRECTION_FRAMEWORK.md` | `1a643f5d0b782a2ecbc636ba5fe6d75d19559d497a3d8ba40165c00c14957718` | `f53a7627a0b82d4c1550ec922ea7b38eea1317de` | `15018d036faa87b99fefbfe196aeaef11c18a17f` | TEXT-COPY / NOT BYTE-IDENTICAL |
| `13_OUTPUT_CONTRACTS_AND_TEMPLATES_v1.1_PROPOSED.md` | `8a7daae5f0d6abb6e13da8c896b1f7012e57a95624bc8e572d02513cd3c55eb8` | `68a3ce2de3122d99fbc8a56152d5d1aeba71ab2d` | `68a3ce2de3122d99fbc8a56152d5d1aeba71ab2d` | BYTE-IDENTICAL |
| `14_FREEPIK_SPACES_WORKFLOW_FRAMEWORK_v1.1_PROPOSED.md` | `93d0009efc14c7a577fa8dfc65cb1f8a69be459e5871ff9d0aa9d2ec7aaade67` | `b28c86f774ea9576490fe5c9e682316371745b2e` | `b28c86f774ea9576490fe5c9e682316371745b2e` | BYTE-IDENTICAL |
| `15_REFERENCE_PACK_AND_LOCKS_v1.1_PROPOSED.md` | `b0bd7cb75eb17851fd361f154bd862dc2ae18eb1e9dbec5dc8eb3662d4ecdb0b` | `46708bc82e16d04947715b6aacc3b8f5f73ba777` | `46708bc82e16d04947715b6aacc3b8f5f73ba777` | BYTE-IDENTICAL |

## Interpretation

The two non-identical Markdown copies remain usable for semantic legacy audit, but their exact original byte representation is not claimed to be preserved. If exact archival fidelity becomes necessary, re-import from the original source files and verify against the recorded checksums.
