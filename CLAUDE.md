# Kaizen OS -- CLAUDE.md

## Project Purpose
This repo powers Kaizen OS: a practitioner-grade HRIS content and product business.
Revenue engine: Gumroad product listings → advisory upsells.
Content engine: Beehiiv newsletters (NL-01 to NL-12) + LinkedIn teasers.

## Stack
- Delivery Hub: GitHub Pages (kaizenos-cmd.github.io/kaizen-os-artifacts/delivery/)
- Gumroad store: gumroad.com/kaizenOS
- Beehiiv: kaizenOS.beehiiv.com
- Notion: Source of truth (Content DB, Product Engine, Sprint Board)
- Vault repos: kz-[domain]-[code]-[suffix] naming convention

## Brand Constraints
- Colors: Dark #0E0E0F | Cyan #00D4FF | Green #00FF94 | Off-White #F4F6FA
- Fonts: Headings = Libre Baskerville, Body = Inter
- Tone: Operator-level, no filler. McKinsey meets builder culture.
- No em dashes in any copy.

## File Rules
- All HTML artifacts: dark-themed, interactive, self-contained single files
- All spreadsheets: live formulas only, never hardcoded values
- Temp files: always clean up after yourself

## Build Commands
- Preview locally: open index.html in browser
- Deploy: git push origin main (GitHub Pages auto-deploys)

## Never Do Without Asking
- Delete any vault repo files
- Push to main with unreviewed changes
- Modify Gumroad product pricing
