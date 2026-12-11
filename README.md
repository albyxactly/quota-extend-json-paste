# Quota Extend JSON (public paste)

## Advertiser Detail slideout (prefill fix)
https://raw.githubusercontent.com/albyxactly/quota-extend-json-paste/main/advertiser_detail_slideout_wired.json

Prefill pattern (same as Margin Rule threshold):
1. Hidden `variableConfigurator` loads `q_yqw_adv_detail` on `open_details`
2. Creates `e_yqw_q4_prefill` / `e_yqw_margin_prefill`
3. Inputs bind those events → `assignCurrentVariable` (not `refresh`)
4. Margin also assigns from grid row `applied_margin` on click
5. Q4 defaults to `Visibility` (`labelValue` must be null, not `""`)
