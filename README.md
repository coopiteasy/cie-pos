

# Coop IT Easy Point of Sale
<!-- /!\ Non OCA Context : Set here the badge of your runbot / runboat instance. -->
[![Pre-commit Status](https://github.com/coopiteasy/cie-pos/actions/workflows/pre-commit.yml/badge.svg?branch=16.0)](https://github.com/coopiteasy/cie-pos/actions/workflows/pre-commit.yml?query=branch%3A16.0)
[![Build Status](https://github.com/coopiteasy/cie-pos/actions/workflows/test.yml/badge.svg?branch=16.0)](https://github.com/coopiteasy/cie-pos/actions/workflows/test.yml?query=branch%3A16.0)
[![codecov](https://codecov.io/gh/coopiteasy/cie-pos/branch/16.0/graph/badge.svg)](https://codecov.io/gh/coopiteasy/cie-pos)
<!-- /!\ Non OCA Context : Set here the badge of your translation instance. -->

<!-- /!\ do not modify above this line -->

Odoo modules for Point of Sale.

<!-- /!\ do not modify below this line -->

<!-- prettier-ignore-start -->

[//]: # (addons)

Available addons
----------------
addon | version | maintainers | summary
--- | --- | --- | ---
[pos_available_in_pos_unlink](pos_available_in_pos_unlink/) | 16.0.1.0.0 |  | Maintains "Available in POS" (`available_in_pos`) value when unchecking "Can be Sold" (`sale_ok`).
[pos_default_quantity](pos_default_quantity/) | 16.0.1.0.0 |  | When adding an order line in the point of sale, this module sets the quantity to a configured default.
[pos_partner_search_simplified](pos_partner_search_simplified/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Limit partner search in the PoS to name and member code
[pos_payworld_wallee](pos_payworld_wallee/) | 16.0.1.0.2 |  | Integrate Odoo POS with Payworld/Wallee cloud payment terminals
[pos_print_receipt_backend](pos_print_receipt_backend/) | 16.0.1.0.1 |  | This module helps you to print and/or email POS receipts from the Odoo backend
[pos_products](pos_products/) | 16.0.1.0.0 |  | Add display weight and supplier information on PoS product cards
[pos_set_pricelist_restrict](pos_set_pricelist_restrict/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Restrict pricelist changes to managers in the Point of Sale
[pos_skip_cash_control](pos_skip_cash_control/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Skip cash control when opening a POS session

[//]: # (end addons)

<!-- prettier-ignore-end -->

## Licenses

This repository is licensed under [AGPL-3.0](LICENSE).

However, each module can have a totally different license, as long as they adhere to Coop IT Easy SC
policy. Consult each module's `__manifest__.py` file, which contains a `license` key
that explains its license.

----
<!-- /!\ Non OCA Context : Set here the full description of your organization. -->
