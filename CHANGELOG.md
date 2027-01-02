# Changelog

---

<details markdown="1">
  <summary>Table of Contents</summary>

<!-- TOC -->
* [Changelog](#changelog)
    * [v0.1.0 (2026-07-10)](#v010--2026-07-10-)
    * [v0.1.1 (2026-07-15)](#v011--2026-07-15-)
    * [v0.2.0 (2026-09-01)](#v020--2026-09-01-)
    * [v0.3.0 (2026-12-13)](#v030--2026-12-13-)
    * [v0.4.0 (2026-12-31)](#v040--2026-12-31-)
    * [v0.4.1 (2027-01-02)](#v041--2027-01-02-)
<!-- TOC -->

</details>

---

## [v0.1.0 (2026-07-10)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.1.0)

- Initial release.

---

## [v0.1.1 (2026-07-15)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.1.1)

- Add dynamic quadrature encoder configuration (set, get, response) messages.
    - Bump following message IDs accordingly.
    - Update docs accordingly.

---

## [v0.2.0 (2026-09-01)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.2.0)

- Update `can_driver` to tagged version v0.6.0.
- Minor cleanup for `README.md`.

---

## [v0.3.0 (2026-12-13)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.3.0)

- Update `can_driver` to tagged version v0.7.0.
- Cleanup minor formatting for `README.md`.
- Correct DBC message name format from `..._get_response` to `..._response`.

---

## [v0.4.0 (2026-12-31)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.4.0)

- Add `mcu_temperature` to the `state` message.
    - Breaking change: DLC increases from 4 to 5 and the `fault`,
      `drv8873s_fault_reg` and `drv8873s_diag_reg` signals shift by 1 byte.
    - Update docs accordingly.

---

## [v0.4.1 (2027-01-02)](https://github.com/scalpelspace/mc_brushed_driver/releases/tag/v0.4.1)

- Update `can_driver` to tagged version v0.7.1.
