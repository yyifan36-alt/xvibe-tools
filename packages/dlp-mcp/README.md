# @xvibe/dlp-mcp — Pre-LLM Local Zero-Trust DLP Firewall & AST Pseudo-Anonymizer

<!-- mcp-name: io.github.yyifan36-alt/dlp-mcp -->

**Zero-Dependency Local `stdio` MCP Server & Unix CLI** supporting **190 infrastructure, database, financial, and security formats** in local RAM (`0 Bytes Uploaded`).

## ⚡ 1-Command Setup for Claude Code & Cursor

```bash
# 1. Mount MCP Server in Claude Code
claude mcp add xvibe-dlp -- npx -y @xvibe/dlp-mcp

# 2. Inject .claude/settings.json Hard Permission Guardrail (blocks raw Read/cat secret leaks)
npx -y @xvibe/dlp-mcp --init

# 3. Unix CLI Pipe Mode
cat production.conf | npx -y @xvibe/dlp-mcp --pipe --slug=085-systemd-unit-env-secret > safe.conf
```

## 🛡️ Supported Appliances (190 Formats)

| Slug | Appliance Name | Primary Domain | Web Sandbox & $19 PRO License |
| :--- | :--- | :--- | :--- |
| `068-kubeconfig-secret-redactor` | **Kubeconfig Secret Redactor** | Kubeconfig Secret | [https://xvibelabs.com/tools/068-kubeconfig-secret-redactor/](https://xvibelabs.com/tools/068-kubeconfig-secret-redactor/) |
| `069-opentelemetry-trace-redactor` | **OpenTelemetry Trace Redactor** | Opentelemetry Trace Redactor | [https://xvibelabs.com/tools/069-opentelemetry-trace-redactor/](https://xvibelabs.com/tools/069-opentelemetry-trace-redactor/) |
| `070-postman-collection-token-redactor` | **Postman Collection Token Redactor** | Postman Collection Token | [https://xvibelabs.com/tools/070-postman-collection-token-redactor/](https://xvibelabs.com/tools/070-postman-collection-token-redactor/) |
| `071-stripe-webhook-payload-scrubber` | **Stripe Webhook Scrubber** | Stripe Webhook Payload | [https://xvibelabs.com/tools/071-stripe-webhook-payload-scrubber/](https://xvibelabs.com/tools/071-stripe-webhook-payload-scrubber/) |
| `072-har-log-network-token-redactor` | **HAR Log Network Token Redactor** | Har Log Network | [https://xvibelabs.com/tools/072-har-log-network-token-redactor/](https://xvibelabs.com/tools/072-har-log-network-token-redactor/) |
| `073-graphql-schema-inspector` | **GraphQLShield Studio** | GraphQL Privacy Studio | [https://xvibelabs.com/tools/073-graphql-schema-inspector/](https://xvibelabs.com/tools/073-graphql-schema-inspector/) |
| `074-sepa-iso20022-xml-sanitizer` | **SEPA ISO 20022 XML Sanitizer** | SEPA ISO 20022 Sanitizer | [https://xvibelabs.com/tools/074-sepa-iso20022-xml-sanitizer/](https://xvibelabs.com/tools/074-sepa-iso20022-xml-sanitizer/) |
| `075-kafka-event-payload-scrubber` | **Kafka Event Payload Scrubber** | Kafka Event Scrubber | [https://xvibelabs.com/tools/075-kafka-event-payload-scrubber/](https://xvibelabs.com/tools/075-kafka-event-payload-scrubber/) |
| `076-prometheus-metrics-label-redactor` | **Prometheus Metrics Label Redactor** | Prometheus Scrubber | [https://xvibelabs.com/tools/076-prometheus-metrics-label-redactor/](https://xvibelabs.com/tools/076-prometheus-metrics-label-redactor/) |
| `077-nacha-ach-batch-file-routing-account-number-scrubber-client-side` | **NACHA ACH Batch File Scrubber** | NACHA ACH Scrubber | [https://xvibelabs.com/tools/077-nacha-ach-batch-file-routing-account-number-scrubber-client-side/](https://xvibelabs.com/tools/077-nacha-ach-batch-file-routing-account-number-scrubber-client-side/) |
| `078-cloudflare-wrangler-toml-api-token-kv-namespace-scrubber-client-side` | **WranglerShield Studio** | Wrangler TOML Scrubber | [https://xvibelabs.com/tools/078-cloudflare-wrangler-toml-api-token-kv-namespace-scrubber-client-side/](https://xvibelabs.com/tools/078-cloudflare-wrangler-toml-api-token-kv-namespace-scrubber-client-side/) |
| `079-helm-values-yaml-image-pull-secret-ingress-tls-key-redactor-local-ram-client-side` | **HelmShield Studio** | Helm Values Scrubber | [https://xvibelabs.com/tools/079-helm-values-yaml-image-pull-secret-ingress-tls-key-redactor-local-ram-client-side/](https://xvibelabs.com/tools/079-helm-values-yaml-image-pull-secret-ingress-tls-key-redactor-local-ram-client-side/) |
| `080-docker-compose-yaml` | **ComposeShield Studio** | Compose Secret Scrubber | [https://xvibelabs.com/tools/080-docker-compose-yaml/](https://xvibelabs.com/tools/080-docker-compose-yaml/) |
| `081-ansible-playbook-vault-vars-yaml-ssh-private-key-password-redactor-local-ram-client-side` | **AnsibleShield Studio** | Ansible Playbook Scrub | [https://xvibelabs.com/tools/081-ansible-playbook-vault-vars-yaml-ssh-private-key-password-redactor-local-ram-client-side/](https://xvibelabs.com/tools/081-ansible-playbook-vault-vars-yaml-ssh-private-key-password-redactor-local-ram-client-side/) |
| `082-pgdump-sql-copy` | **PgDumpShield Studio** | pg_dump SQL PII Scrub | [https://xvibelabs.com/tools/082-pgdump-sql-copy/](https://xvibelabs.com/tools/082-pgdump-sql-copy/) |
| `083-wireguard-wg0-conf` | **WireGuardShield Studio** | WG Config Scrubber | [https://xvibelabs.com/tools/083-wireguard-wg0-conf/](https://xvibelabs.com/tools/083-wireguard-wg0-conf/) |
| `084-elasticsearch-bulk-ndjson` | **ElasticBulkShield Studio** | ES _bulk NDJSON Scrubber | [https://xvibelabs.com/tools/084-elasticsearch-bulk-ndjson/](https://xvibelabs.com/tools/084-elasticsearch-bulk-ndjson/) |
| `085-systemd-unit-env-secret` | **SystemdShield Studio** | Systemd Unit Redactor | [https://xvibelabs.com/tools/085-systemd-unit-env-secret/](https://xvibelabs.com/tools/085-systemd-unit-env-secret/) |
| `086-redis-conf-acl-scrubber` | **RedisShield Studio** | Redis ACL Scrubber | [https://xvibelabs.com/tools/086-redis-conf-acl-scrubber/](https://xvibelabs.com/tools/086-redis-conf-acl-scrubber/) |
| `087-nginx-access-log` | **NginxLogShield** | Nginx Access Log | [https://xvibelabs.com/tools/087-nginx-access-log/](https://xvibelabs.com/tools/087-nginx-access-log/) |
| `088-datadog-agent-yaml` | **DatadogYamlShield** | Datadog Agent YAML Guard | [https://xvibelabs.com/tools/088-datadog-agent-yaml/](https://xvibelabs.com/tools/088-datadog-agent-yaml/) |
| `089-salesforce-apex-debug` | **ApexLogShield** | Salesforce Apex Log Guard | [https://xvibelabs.com/tools/089-salesforce-apex-debug/](https://xvibelabs.com/tools/089-salesforce-apex-debug/) |
| `090-openapi-swagger-spec` | **OpenAPIShield** | OpenAPI Swagger Guard | [https://xvibelabs.com/tools/090-openapi-swagger-spec/](https://xvibelabs.com/tools/090-openapi-swagger-spec/) |
| `091-aws-cloudtrail-event-json` | **CloudTrailShield** | AWS CloudTrail JSON Guard | [https://xvibelabs.com/tools/091-aws-cloudtrail-event-json/](https://xvibelabs.com/tools/091-aws-cloudtrail-event-json/) |
| `092-ofx-qfx-bank` | **OfxBankShield** | OFX QFX Bank Guard | [https://xvibelabs.com/tools/092-ofx-qfx-bank/](https://xvibelabs.com/tools/092-ofx-qfx-bank/) |
| `093-saml-assertion-xml-signature` | **SamlXmlShield** | SAML XML Redactor | [https://xvibelabs.com/tools/093-saml-assertion-xml-signature/](https://xvibelabs.com/tools/093-saml-assertion-xml-signature/) |
| `094-istio-envoy-config` | **EnvoyConfigShield** | Envoy Config Redactor | [https://xvibelabs.com/tools/094-istio-envoy-config/](https://xvibelabs.com/tools/094-istio-envoy-config/) |
| `095-hashicorp-nomad-jobspec-hcl` | **NomadHclShield** | Nomad HCL Redactor | [https://xvibelabs.com/tools/095-hashicorp-nomad-jobspec-hcl/](https://xvibelabs.com/tools/095-hashicorp-nomad-jobspec-hcl/) |
| `096-jupyter-notebook-ipynb` | **IpynbCellShield** | Jupyter .ipynb Redactor | [https://xvibelabs.com/tools/096-jupyter-notebook-ipynb/](https://xvibelabs.com/tools/096-jupyter-notebook-ipynb/) |
| `097-apache-parquet-pii-column` | **ParquetColumnShield** | Parquet PII Scrubber | [https://xvibelabs.com/tools/097-apache-parquet-pii-column/](https://xvibelabs.com/tools/097-apache-parquet-pii-column/) |
| `098-protobuf-binary` | **ProtobufWireShield** | Protobuf Wire Redactor | [https://xvibelabs.com/tools/098-protobuf-binary/](https://xvibelabs.com/tools/098-protobuf-binary/) |
| `099-geojson-spatial-coordinate-pre` | **GeoJsonCoordShield** | GeoJSON Privacy Scrubber | [https://xvibelabs.com/tools/099-geojson-spatial-coordinate-pre/](https://xvibelabs.com/tools/099-geojson-spatial-coordinate-pre/) |
| `100-kerberos-krb5-keytab` | **Krb5KeytabShield** | Kerberos krb5 Redactor | [https://xvibelabs.com/tools/100-kerberos-krb5-keytab/](https://xvibelabs.com/tools/100-kerberos-krb5-keytab/) |
| `101-micro-saas` | **SaaSEnvShield** | SaaS .env Secret Redactor | [https://xvibelabs.com/tools/101-micro-saas/](https://xvibelabs.com/tools/101-micro-saas/) |
| `102-webrtc-sdp-ice-candidate` | **WebRtcSdpShield** | WebRTC SDP & ICE Scrubber | [https://xvibelabs.com/tools/102-webrtc-sdp-ice-candidate/](https://xvibelabs.com/tools/102-webrtc-sdp-ice-candidate/) |
| `103-varnish-vcl-ban` | **VarnishVclShield** | Varnish VCL Scrubber | [https://xvibelabs.com/tools/103-varnish-vcl-ban/](https://xvibelabs.com/tools/103-varnish-vcl-ban/) |
| `104-mosquitto-mqtt-passwd-acl` | **MosquittoAclShield** | MQTT Config & ACL Scrubber | [https://xvibelabs.com/tools/104-mosquitto-mqtt-passwd-acl/](https://xvibelabs.com/tools/104-mosquitto-mqtt-passwd-acl/) |
| `105-fba-sku-profitability-analyzer` | **Fbaskustudio** | FBA Margin Auditor | [https://xvibelabs.com/tools/105-fba-sku-profitability-analyzer/](https://xvibelabs.com/tools/105-fba-sku-profitability-analyzer/) |
| `106-thermal-shipping-label-4x6` | **Thermallabelstudio** | 4x6 Thermal Label Studio | [https://xvibelabs.com/tools/106-thermal-shipping-label-4x6/](https://xvibelabs.com/tools/106-thermal-shipping-label-4x6/) |
| `107-allocate-freight-customs-duty` | **Landedcoststudio** | Landed Cost & Duty Studio | [https://xvibelabs.com/tools/107-allocate-freight-customs-duty/](https://xvibelabs.com/tools/107-allocate-freight-customs-duty/) |
| `108-print-demand-profit-calculator` | **PodMargin Studio** | POD Seller Profit Calc | [https://xvibelabs.com/tools/108-print-demand-profit-calculator/](https://xvibelabs.com/tools/108-print-demand-profit-calculator/) |
| `109-landed-cost-calculator` | **LandedCost Studio** | Landed Cost & Duty Audit | [https://xvibelabs.com/tools/109-landed-cost-calculator/](https://xvibelabs.com/tools/109-landed-cost-calculator/) |
| `110-break-even-roas-calculator` | **RoasMargin Studio** | Break-Even ROAS & CPA | [https://xvibelabs.com/tools/110-break-even-roas-calculator/](https://xvibelabs.com/tools/110-break-even-roas-calculator/) |
| `111-reorder-point-calculator` | **ReorderStock Studio** | Reorder Point & Safety Stock | [https://xvibelabs.com/tools/111-reorder-point-calculator/](https://xvibelabs.com/tools/111-reorder-point-calculator/) |
| `112-markup-calculator` | **MarkupMargin Studio** | Wholesale Markup & Margin | [https://xvibelabs.com/tools/112-markup-calculator/](https://xvibelabs.com/tools/112-markup-calculator/) |
| `113-stripe-fee-calculator` | **GatewayFee Studio** | Stripe & PayPal Fee Audit | [https://xvibelabs.com/tools/113-stripe-fee-calculator/](https://xvibelabs.com/tools/113-stripe-fee-calculator/) |
| `114-price-elasticity-calculator` | **ElasticityMargin Studio** | Price Elasticity & Promo | [https://xvibelabs.com/tools/114-price-elasticity-calculator/](https://xvibelabs.com/tools/114-price-elasticity-calculator/) |
| `115-dropshipping-ad-spend-profit` | **DropProfit Studio** | Dropshipping Ad Profit | [https://xvibelabs.com/tools/115-dropshipping-ad-spend-profit/](https://xvibelabs.com/tools/115-dropshipping-ad-spend-profit/) |
| `116-subscription-churn-ltv-calcula` | **ChurnLtv Studio** | Churn & LTV Calculator | [https://xvibelabs.com/tools/116-subscription-churn-ltv-calcula/](https://xvibelabs.com/tools/116-subscription-churn-ltv-calcula/) |
| `117-b2b-net-invoice` | **NetTerms Studio** | B2B Net 30 Invoice | [https://xvibelabs.com/tools/117-b2b-net-invoice/](https://xvibelabs.com/tools/117-b2b-net-invoice/) |
| `118-wholesale-bundle-margin-calcul` | **BundleTier Studio** | Wholesale Bundle Margin | [https://xvibelabs.com/tools/118-wholesale-bundle-margin-calcul/](https://xvibelabs.com/tools/118-wholesale-bundle-margin-calcul/) |
| `119-buy-now-pay-later` | **BNPLMargin Studio** | BNPL Merchant Fee Math | [https://xvibelabs.com/tools/119-buy-now-pay-later/](https://xvibelabs.com/tools/119-buy-now-pay-later/) |
| `120-influencer-affiliate-commissio` | **CreatorTier Studio** | Affiliate Commission Math | [https://xvibelabs.com/tools/120-influencer-affiliate-commissio/](https://xvibelabs.com/tools/120-influencer-affiliate-commissio/) |
| `121-return-restocking-fee` | **ReturnMargin Studio** | Return & Restocking Math | [https://xvibelabs.com/tools/121-return-restocking-fee/](https://xvibelabs.com/tools/121-return-restocking-fee/) |
| `122-custom-packaging-moq-unit` | **PackMOQ Studio** | Packaging MOQ Audit | [https://xvibelabs.com/tools/122-custom-packaging-moq-unit/](https://xvibelabs.com/tools/122-custom-packaging-moq-unit/) |
| `123-ecommerce-sales-tax-economic` | **NexusGuard Studio** | Sales Tax Nexus Audit | [https://xvibelabs.com/tools/123-ecommerce-sales-tax-economic/](https://xvibelabs.com/tools/123-ecommerce-sales-tax-economic/) |
| `124-warranty-replacement-claim-def` | **WarrantyReserve Studio** | Warranty Reserve Audit | [https://xvibelabs.com/tools/124-warranty-replacement-claim-def/](https://xvibelabs.com/tools/124-warranty-replacement-claim-def/) |
| `125-flash-sale-lightning-deal` | **FlashDeal Studio** | Flash Sale Profit Audit | [https://xvibelabs.com/tools/125-flash-sale-lightning-deal/](https://xvibelabs.com/tools/125-flash-sale-lightning-deal/) |
| `126-shopify-pos-retail-staff` | **RetailPOS Studio** | Retail POS Break-Even | [https://xvibelabs.com/tools/126-shopify-pos-retail-staff/](https://xvibelabs.com/tools/126-shopify-pos-retail-staff/) |
| `127-order-protection-shipping-insu` | **ShipProtect Studio** | Shipping Protection Audit | [https://xvibelabs.com/tools/127-order-protection-shipping-insu/](https://xvibelabs.com/tools/127-order-protection-shipping-insu/) |
| `128-post-purchase-one-click` | **OneClickROI Studio** | Post-Purchase Upsell ROI | [https://xvibelabs.com/tools/128-post-purchase-one-click/](https://xvibelabs.com/tools/128-post-purchase-one-click/) |
| `129-abandoned-cart-sms-email` | **CartLadder Studio** | Cart Recovery ROI Audit | [https://xvibelabs.com/tools/129-abandoned-cart-sms-email/](https://xvibelabs.com/tools/129-abandoned-cart-sms-email/) |
| `130-warehouse-safety-stock-reorder` | **ReorderGuard Studio** | Safety Stock & Reorder | [https://xvibelabs.com/tools/130-warehouse-safety-stock-reorder/](https://xvibelabs.com/tools/130-warehouse-safety-stock-reorder/) |
| `131-multi-channel-inventory-sync` | **ChannelBuffer Studio** | Multi-Channel Holdback | [https://xvibelabs.com/tools/131-multi-channel-inventory-sync/](https://xvibelabs.com/tools/131-multi-channel-inventory-sync/) |
| `132-product-sample-seeding-influen` | **PRSeedROI Studio** | PR Box & Seeding ROI | [https://xvibelabs.com/tools/132-product-sample-seeding-influen/](https://xvibelabs.com/tools/132-product-sample-seeding-influen/) |
| `133-seasonal-pre-order-deposit` | **PreOrderCash Studio** | Pre-Order & Factory Cash | [https://xvibelabs.com/tools/133-seasonal-pre-order-deposit/](https://xvibelabs.com/tools/133-seasonal-pre-order-deposit/) |
| `134-merchant-cash-advance-shopify` | **MCATrueAPR Studio** | MCA Factor & True APR | [https://xvibelabs.com/tools/134-merchant-cash-advance-shopify/](https://xvibelabs.com/tools/134-merchant-cash-advance-shopify/) |
| `135-shopify-international-cross-bo` | **CrossBorderDDP Studio** | Cross-Border DDP & VAT | [https://xvibelabs.com/tools/135-shopify-international-cross-bo/](https://xvibelabs.com/tools/135-shopify-international-cross-bo/) |
| `136-trade-show-booth-calculator` | **ExpoMargin Studio** | Expo Booth & B2B ROI | [https://xvibelabs.com/tools/136-trade-show-booth-calculator/](https://xvibelabs.com/tools/136-trade-show-booth-calculator/) |
| `137-retail-store-shelf-slotting` | **ShelfSlotROI Studio** | Slotting & Retail Margin | [https://xvibelabs.com/tools/137-retail-store-shelf-slotting/](https://xvibelabs.com/tools/137-retail-store-shelf-slotting/) |
| `138-chargeback-representment-visa` | **ChargebackGuard Studio** | Chargeback Win-Rate ROI | [https://xvibelabs.com/tools/138-chargeback-representment-visa/](https://xvibelabs.com/tools/138-chargeback-representment-visa/) |
| `139-ecommerce-dead-stock-inventory` | **DeadStockCash Studio** | Dead Stock Cash Recovery | [https://xvibelabs.com/tools/139-ecommerce-dead-stock-inventory/](https://xvibelabs.com/tools/139-ecommerce-dead-stock-inventory/) |
| `140-ecommerce-product-photography` | **CreativeROI Studio** | UGC & Shoot ROI Math | [https://xvibelabs.com/tools/140-ecommerce-product-photography/](https://xvibelabs.com/tools/140-ecommerce-product-photography/) |
| `141-ecommerce-3pl-pick-pack` | **DimWeight3PL Studio** | 3PL Pick-Pack & DIM Math | [https://xvibelabs.com/tools/141-ecommerce-3pl-pick-pack/](https://xvibelabs.com/tools/141-ecommerce-3pl-pick-pack/) |
| `142-shopify-or-amazon-or` | **TikTokGMVMax Studio** | TikTok Shop GMV Max ROI | [https://xvibelabs.com/tools/142-shopify-or-amazon-or/](https://xvibelabs.com/tools/142-shopify-or-amazon-or/) |
| `143-amazon-fba-inbound-placement` | **FBAPlacement Studio** | FBA Placement Fee Math | [https://xvibelabs.com/tools/143-amazon-fba-inbound-placement/](https://xvibelabs.com/tools/143-amazon-fba-inbound-placement/) |
| `144-international-ddp-vs-calculato` | **DutyClearDDP Studio** | DDP vs DDU Duty Audit | [https://xvibelabs.com/tools/144-international-ddp-vs-calculato/](https://xvibelabs.com/tools/144-international-ddp-vs-calculato/) |
| `145-klarna-affirm-afterpay-bnpl` | **BNPLMargin Studio** | BNPL Fee & AOV Audit | [https://xvibelabs.com/tools/145-klarna-affirm-afterpay-bnpl/](https://xvibelabs.com/tools/145-klarna-affirm-afterpay-bnpl/) |
| `146-amazon-awd-upstream-storage` | **AWDReplenish Studio** | AWD vs FBA Storage Audit | [https://xvibelabs.com/tools/146-amazon-awd-upstream-storage/](https://xvibelabs.com/tools/146-amazon-awd-upstream-storage/) |
| `147-tiktok-shop-affiliate-sample` | **SampleGuardTTS Studio** | TikTok Sample ROI Audit | [https://xvibelabs.com/tools/147-tiktok-shop-affiliate-sample/](https://xvibelabs.com/tools/147-tiktok-shop-affiliate-sample/) |
| `148-amazon-vine-review-enrollment` | **VinePayback Studio** | Amazon Vine ROI Audit | [https://xvibelabs.com/tools/148-amazon-vine-review-enrollment/](https://xvibelabs.com/tools/148-amazon-vine-review-enrollment/) |
| `149-us-import-tariff-duty` | **TariffShield301 Studio** | US Tariff & Section 301 Audit | [https://xvibelabs.com/tools/149-us-import-tariff-duty/](https://xvibelabs.com/tools/149-us-import-tariff-duty/) |
| `150-amazon-brand-referral-bonus` | **BrandReferral10 Studio** | Amazon 10% Referral Bonus | [https://xvibelabs.com/tools/150-amazon-brand-referral-bonus/](https://xvibelabs.com/tools/150-amazon-brand-referral-bonus/) |
| `151-patreon-substack-paid-newslett` | **CreatorPayout Studio** | Substack vs Patreon Fees | [https://xvibelabs.com/tools/151-patreon-substack-paid-newslett/](https://xvibelabs.com/tools/151-patreon-substack-paid-newslett/) |
| `152-dental-medspa-patient-financin` | **PatientFiMD Studio** | Patient Financing MDR | [https://xvibelabs.com/tools/152-dental-medspa-patient-financin/](https://xvibelabs.com/tools/152-dental-medspa-patient-financin/) |
| `153-ebay-promoted-listings-advance` | **eBayAdMargin Studio** | eBay Promoted Ads Margin | [https://xvibelabs.com/tools/153-ebay-promoted-listings-advance/](https://xvibelabs.com/tools/153-ebay-promoted-listings-advance/) |
| `154-gym-fitness-classpass` | **ClassYield Studio** | ClassPass Studio Margin | [https://xvibelabs.com/tools/154-gym-fitness-classpass/](https://xvibelabs.com/tools/154-gym-fitness-classpass/) |
| `155-cold-chain-insulated-mailer` | **ColdPackROI Studio** | Cold-Chain Shipping ROI | [https://xvibelabs.com/tools/155-cold-chain-insulated-mailer/](https://xvibelabs.com/tools/155-cold-chain-insulated-mailer/) |
| `156-craft-fair-vendor-calculator` | **BoothProfit Studio** | Craft Fair Booth ROI | [https://xvibelabs.com/tools/156-craft-fair-vendor-calculator/](https://xvibelabs.com/tools/156-craft-fair-vendor-calculator/) |
| `157-airbnb-vrbo-short-term` | **STRYield Studio** | Airbnb vs Vrbo Margin | [https://xvibelabs.com/tools/157-airbnb-vrbo-short-term/](https://xvibelabs.com/tools/157-airbnb-vrbo-short-term/) |
| `158-etsy-offsite-ads-mandatory` | **EtsyOffsite Studio** | Etsy Offsite Ads Margin | [https://xvibelabs.com/tools/158-etsy-offsite-ads-mandatory/](https://xvibelabs.com/tools/158-etsy-offsite-ads-mandatory/) |
| `159-frozen-food-ecommerce-shipping` | **DryIceBox Studio** | Frozen DTC Dry Ice | [https://xvibelabs.com/tools/159-frozen-food-ecommerce-shipping/](https://xvibelabs.com/tools/159-frozen-food-ecommerce-shipping/) |
| `160-medical-billing-clearinghouse` | **ClaimYield835 Studio** | RCM & Claim Denial ROI | [https://xvibelabs.com/tools/160-medical-billing-clearinghouse/](https://xvibelabs.com/tools/160-medical-billing-clearinghouse/) |
| `161-atm-operator-independent-deplo` | **ATMVaultROI Studio** | ATM Route & Vault ROI | [https://xvibelabs.com/tools/161-atm-operator-independent-deplo/](https://xvibelabs.com/tools/161-atm-operator-independent-deplo/) |
| `162-commercial-pressure-washing-fl` | **RigWashROI Studio** | Soft Wash & Fleet Rig ROI | [https://xvibelabs.com/tools/162-commercial-pressure-washing-fl/](https://xvibelabs.com/tools/162-commercial-pressure-washing-fl/) |
| `163-auto-detailing-ceramic-coating` | **DetailBayROI Studio** | Ceramic & PPF Bay ROI | [https://xvibelabs.com/tools/163-auto-detailing-ceramic-coating/](https://xvibelabs.com/tools/163-auto-detailing-ceramic-coating/) |
| `164-food-truck-commissary-kitchen` | **TruckPitchROI Studio** | Food Truck & Pitch ROI | [https://xvibelabs.com/tools/164-food-truck-commissary-kitchen/](https://xvibelabs.com/tools/164-food-truck-commissary-kitchen/) |
| `165-veterinary-clinic-pet-insuranc` | **VetPlanROI Studio** | Vet Wellness & DVM ROI | [https://xvibelabs.com/tools/165-veterinary-clinic-pet-insuranc/](https://xvibelabs.com/tools/165-veterinary-clinic-pet-insuranc/) |
| `166-tree-service-arborist-crane` | **ArborRigROI Studio** | Tree Service & Crane ROI | [https://xvibelabs.com/tools/166-tree-service-arborist-crane/](https://xvibelabs.com/tools/166-tree-service-arborist-crane/) |
| `167-wedding-venue-banquet-hall` | **VenueYieldROI Studio** | Wedding Venue & Bar ROI | [https://xvibelabs.com/tools/167-wedding-venue-banquet-hall/](https://xvibelabs.com/tools/167-wedding-venue-banquet-hall/) |
| `168-martial-arts-bjj-gym` | **MatYieldBJJ Studio** | BJJ & Martial Arts ROI | [https://xvibelabs.com/tools/168-martial-arts-bjj-gym/](https://xvibelabs.com/tools/168-martial-arts-bjj-gym/) |
| `169-doggy-daycare-pet-boarding` | **KennelYieldROI Studio** | Pet Boarding & Daycare ROI | [https://xvibelabs.com/tools/169-doggy-daycare-pet-boarding/](https://xvibelabs.com/tools/169-doggy-daycare-pet-boarding/) |
| `170-dumpster-rental-roll-off` | **RollOffYield Studio** | Dumpster & Roll-Off ROI | [https://xvibelabs.com/tools/170-dumpster-rental-roll-off/](https://xvibelabs.com/tools/170-dumpster-rental-roll-off/) |
| `171-towing-roadside-assistance-mot` | **TowHookROI Studio** | Towing & Impound Lot ROI | [https://xvibelabs.com/tools/171-towing-roadside-assistance-mot/](https://xvibelabs.com/tools/171-towing-roadside-assistance-mot/) |
| `172-optometry-optical-dispensary-f` | **OpticalBoardROI Studio** | Optical & VSP/EyeMed ROI | [https://xvibelabs.com/tools/172-optometry-optical-dispensary-f/](https://xvibelabs.com/tools/172-optometry-optical-dispensary-f/) |
| `173-self-storage-facility-climate` | **StorageYieldROI Studio** | Self-Storage & ECRI ROI | [https://xvibelabs.com/tools/173-self-storage-facility-climate/](https://xvibelabs.com/tools/173-self-storage-facility-climate/) |
| `174-car-wash-tunnel-unlimited` | **TunnelClubROI Studio** | Car Wash Club & Churn ROI | [https://xvibelabs.com/tools/174-car-wash-tunnel-unlimited/](https://xvibelabs.com/tools/174-car-wash-tunnel-unlimited/) |
| `175-vending-machine-micro-market` | **VendRouteROI Studio** | Vending & Micro-Market ROI | [https://xvibelabs.com/tools/175-vending-machine-micro-market/](https://xvibelabs.com/tools/175-vending-machine-micro-market/) |
| `176-lawn-care-landscaping-mowing` | **LawnRouteROI Studio** | Lawn Route & Mower ROI | [https://xvibelabs.com/tools/176-lawn-care-landscaping-mowing/](https://xvibelabs.com/tools/176-lawn-care-landscaping-mowing/) |
| `177-roofing-contractor-asphalt-shi` | **RoofSquareROI Studio** | Roofing Square & O&P ROI | [https://xvibelabs.com/tools/177-roofing-contractor-asphalt-shi/](https://xvibelabs.com/tools/177-roofing-contractor-asphalt-shi/) |
| `178-solar-installer-residential-pp` | **SolarRedlineROI Studio** | Solar PPW & Redline ROI | [https://xvibelabs.com/tools/178-solar-installer-residential-pp/](https://xvibelabs.com/tools/178-solar-installer-residential-pp/) |
| `179-pharmacy-independent-dir-fee` | **RxMarginNADAC Studio** | Pharmacy PBM & NADAC ROI | [https://xvibelabs.com/tools/179-pharmacy-independent-dir-fee/](https://xvibelabs.com/tools/179-pharmacy-independent-dir-fee/) |
| `180-hvac-plumbing-flat-rate` | **PricebookROI Studio** | HVAC & Plumbing Flat-Rate | [https://xvibelabs.com/tools/180-hvac-plumbing-flat-rate/](https://xvibelabs.com/tools/180-hvac-plumbing-flat-rate/) |
| `181-photobooth-event-rental` | **BoothYield360 Studio** | 360 & DSLR Photo Booth ROI | [https://xvibelabs.com/tools/181-photobooth-event-rental/](https://xvibelabs.com/tools/181-photobooth-event-rental/) |
| `182-junk-removal-hauling-truck` | **HaulBedROI Studio** | Junk Removal Bed Margin | [https://xvibelabs.com/tools/182-junk-removal-hauling-truck/](https://xvibelabs.com/tools/182-junk-removal-hauling-truck/) |
| `183-carpet-cleaning-upholstery-tru` | **WandYieldHWE Studio** | Carpet Truckmount ROI | [https://xvibelabs.com/tools/183-carpet-cleaning-upholstery-tru/](https://xvibelabs.com/tools/183-carpet-cleaning-upholstery-tru/) |
| `184-pest-control-route-density` | **PestRouteROI Studio** | Pest Control Route ROI | [https://xvibelabs.com/tools/184-pest-control-route-density/](https://xvibelabs.com/tools/184-pest-control-route-density/) |
| `185-medspa-botox-filler-neurotoxin` | **ToxYieldMedSpa Studio** | MedSpa Botox & Laser ROI | [https://xvibelabs.com/tools/185-medspa-botox-filler-neurotoxin/](https://xvibelabs.com/tools/185-medspa-botox-filler-neurotoxin/) |
| `186-portable-toilet-restroom-trail` | **PortaRouteROI Studio** | Portable Toilet Route ROI | [https://xvibelabs.com/tools/186-portable-toilet-restroom-trail/](https://xvibelabs.com/tools/186-portable-toilet-restroom-trail/) |
| `187-epoxy-garage-floor-coating` | **FlakeCoatROI Studio** | Epoxy Floor Coating ROI | [https://xvibelabs.com/tools/187-epoxy-garage-floor-coating/](https://xvibelabs.com/tools/187-epoxy-garage-floor-coating/) |
| `188-moving-company-movers` | **MoveCrewROI Studio** | Moving Fleet Crew ROI | [https://xvibelabs.com/tools/188-moving-company-movers/](https://xvibelabs.com/tools/188-moving-company-movers/) |
| `189-gutter-guard-seamless-aluminum` | **GutterCoilROI Studio** | Seamless Gutter & Guard | [https://xvibelabs.com/tools/189-gutter-guard-seamless-aluminum/](https://xvibelabs.com/tools/189-gutter-guard-seamless-aluminum/) |
| `190-window-tinting-ppf-wrap` | **TintRollROI Studio** | Window Tint & Wrap ROI | [https://xvibelabs.com/tools/190-window-tinting-ppf-wrap/](https://xvibelabs.com/tools/190-window-tinting-ppf-wrap/) |
| `191-swimming-pool-maintenance-week` | **PoolRouteROI Studio** | Pool Service Route ROI | [https://xvibelabs.com/tools/191-swimming-pool-maintenance-week/](https://xvibelabs.com/tools/191-swimming-pool-maintenance-week/) |
| `192-wood-vinyl-fence-installation` | **FencePostROI Studio** | Fence Post & Gate ROI | [https://xvibelabs.com/tools/192-wood-vinyl-fence-installation/](https://xvibelabs.com/tools/192-wood-vinyl-fence-installation/) |
| `193-chiropractor-spinal-decompress` | **SpineCareROI Studio** | Chiro Decompression ROI | [https://xvibelabs.com/tools/193-chiropractor-spinal-decompress/](https://xvibelabs.com/tools/193-chiropractor-spinal-decompress/) |
| `194-screen-printing-plastisol-ink` | **ScreenPressROI Studio** | Screen Print & Stitch ROI | [https://xvibelabs.com/tools/194-screen-printing-plastisol-ink/](https://xvibelabs.com/tools/194-screen-printing-plastisol-ink/) |
| `195-spray-foam-insulation-open` | **FoamBoardFtROI Studio** | Spray Foam Board-Ft ROI | [https://xvibelabs.com/tools/195-spray-foam-insulation-open/](https://xvibelabs.com/tools/195-spray-foam-insulation-open/) |
| `196-septic-tank-pumping-vacuum` | **SepticVacROI Studio** | Septic Vac-Truck ROI | [https://xvibelabs.com/tools/196-septic-tank-pumping-vacuum/](https://xvibelabs.com/tools/196-septic-tank-pumping-vacuum/) |
| `197-asphalt-paving-sealcoating-dri` | **PaveSealROI Studio** | Asphalt & Sealcoat ROI | [https://xvibelabs.com/tools/197-asphalt-paving-sealcoating-dri/](https://xvibelabs.com/tools/197-asphalt-paving-sealcoating-dri/) |
| `198-windshield-glass-replacement-a` | **GlassADASROI Studio** | Auto Glass & ADAS ROI | [https://xvibelabs.com/tools/198-windshield-glass-replacement-a/](https://xvibelabs.com/tools/198-windshield-glass-replacement-a/) |
| `199-holiday-christmas-light-instal` | **Holiday Christmas Light Instal** | Holiday Light Lease ROI | [https://xvibelabs.com/tools/199-holiday-christmas-light-instal/](https://xvibelabs.com/tools/199-holiday-christmas-light-instal/) |
| `200-chimney-sweep-creosote-rotary` | **Chimney Sweep Creosote Rotary** | Chimney Sweep & Liner ROI | [https://xvibelabs.com/tools/200-chimney-sweep-creosote-rotary/](https://xvibelabs.com/tools/200-chimney-sweep-creosote-rotary/) |
| `201-stump-grinding-cutter-wheel` | **Stump Grinding Cutter Wheel** | Stump Grinding Wheel ROI | [https://xvibelabs.com/tools/201-stump-grinding-cutter-wheel/](https://xvibelabs.com/tools/201-stump-grinding-cutter-wheel/) |
| `202-laundromat-card-reader-washer` | **Laundromat Card Reader Washer** | Laundromat Turns & WDF ROI | [https://xvibelabs.com/tools/202-laundromat-card-reader-washer/](https://xvibelabs.com/tools/202-laundromat-card-reader-washer/) |
| `203-parking-lot-striping-thermopla` | **Parking Lot Striping Thermopla** | Parking Lot Striping ROI | [https://xvibelabs.com/tools/203-parking-lot-striping-thermopla/](https://xvibelabs.com/tools/203-parking-lot-striping-thermopla/) |
| `204-power-generator-standby-home` | **Power Generator Standby Home** | Standby Generator ROI | [https://xvibelabs.com/tools/204-power-generator-standby-home/](https://xvibelabs.com/tools/204-power-generator-standby-home/) |
| `205-water-damage-restoration-dehum` | **Water Damage Restoration Dehum** | Water Mitigation & Drying | [https://xvibelabs.com/tools/205-water-damage-restoration-dehum/](https://xvibelabs.com/tools/205-water-damage-restoration-dehum/) |
| `206-garage-door-torsion-spring` | **Garage Door Torsion Spring** | Garage Door Spring ROI | [https://xvibelabs.com/tools/206-garage-door-torsion-spring/](https://xvibelabs.com/tools/206-garage-door-torsion-spring/) |
| `207-foundation-repair-helical-pier` | **Foundation Repair Helical Pier** | Foundation Pier & Crawl ROI | [https://xvibelabs.com/tools/207-foundation-repair-helical-pier/](https://xvibelabs.com/tools/207-foundation-repair-helical-pier/) |
| `208-locksmith-automotive-transpond` | **Locksmith Automotive Transpond** | Auto Locksmith Fob ROI | [https://xvibelabs.com/tools/208-locksmith-automotive-transpond/](https://xvibelabs.com/tools/208-locksmith-automotive-transpond/) |
| `209-appliance-repair-diagnostic-tr` | **Appliance Repair Diagnostic Tr** | Appliance Diagnostic ROI | [https://xvibelabs.com/tools/209-appliance-repair-diagnostic-tr/](https://xvibelabs.com/tools/209-appliance-repair-diagnostic-tr/) |
| `210-sod-installation-pallet-kentuc` | **Sod Installation Pallet Kentuc** | Sod Installation Pallet ROI | [https://xvibelabs.com/tools/210-sod-installation-pallet-kentuc/](https://xvibelabs.com/tools/210-sod-installation-pallet-kentuc/) |
| `211-mobile-pet-grooming-hydrobath` | **Mobile Pet Grooming Hydrobath** | Mobile Pet Grooming ROI | [https://xvibelabs.com/tools/211-mobile-pet-grooming-hydrobath/](https://xvibelabs.com/tools/211-mobile-pet-grooming-hydrobath/) |
| `212-concrete-mudjacking-polyuretha` | **Concrete Mudjacking Polyuretha** | Poly Foam Slab Lift ROI | [https://xvibelabs.com/tools/212-concrete-mudjacking-polyuretha/](https://xvibelabs.com/tools/212-concrete-mudjacking-polyuretha/) |
| `213-drywall-taping-mudding-finishi` | **Drywall Taping Mudding Finishi** | Drywall Level 5 Finish ROI | [https://xvibelabs.com/tools/213-drywall-taping-mudding-finishi/](https://xvibelabs.com/tools/213-drywall-taping-mudding-finishi/) |
| `214-pool-leak-detection-acoustic` | **Pool Leak Detection Acoustic** | Pool Leak Detection ROI | [https://xvibelabs.com/tools/214-pool-leak-detection-acoustic/](https://xvibelabs.com/tools/214-pool-leak-detection-acoustic/) |
| `215-hydrovac-excavation-potholing` | **Hydrovac Excavation Potholing** | Hydrovac Rig & Slurry ROI | [https://xvibelabs.com/tools/215-hydrovac-excavation-potholing/](https://xvibelabs.com/tools/215-hydrovac-excavation-potholing/) |
| `216-boat-shrink-wrap-winterization` | **Boat Shrink Wrap Winterization** | Boat Shrink Wrap & Winter ROI | [https://xvibelabs.com/tools/216-boat-shrink-wrap-winterization/](https://xvibelabs.com/tools/216-boat-shrink-wrap-winterization/) |
| `217-fire-sprinkler-backflow-preven` | **Fire Sprinkler Backflow Preven** | Fire Sprinkler & Backflow ROI | [https://xvibelabs.com/tools/217-fire-sprinkler-backflow-preven/](https://xvibelabs.com/tools/217-fire-sprinkler-backflow-preven/) |
| `218-elevator-hydraulic-jack-seal` | **Elevator Hydraulic Jack Seal** | Elevator Hydraulic & PM ROI | [https://xvibelabs.com/tools/218-elevator-hydraulic-jack-seal/](https://xvibelabs.com/tools/218-elevator-hydraulic-jack-seal/) |
| `219-biohazard-trauma-crime-scene` | **BioTraumaROI Studio** | Biohazard Remediation | [https://xvibelabs.com/tools/219-biohazard-trauma-crime-scene/](https://xvibelabs.com/tools/219-biohazard-trauma-crime-scene/) |
| `220-hardwood-floor-drum-sanding` | **SandCoatROI Studio** | Hardwood Refinishing | [https://xvibelabs.com/tools/220-hardwood-floor-drum-sanding/](https://xvibelabs.com/tools/220-hardwood-floor-drum-sanding/) |
| `221-ice-dam-low-pressure` | **SteamDamROI Studio** | Ice Dam Removal | [https://xvibelabs.com/tools/221-ice-dam-low-pressure/](https://xvibelabs.com/tools/221-ice-dam-low-pressure/) |
| `222-artificial-turf-pet-odor` | **TurfInfillROI Studio** | Turf Pet Odor | [https://xvibelabs.com/tools/222-artificial-turf-pet-odor/](https://xvibelabs.com/tools/222-artificial-turf-pet-odor/) |
| `223-commercial-kitchen-hood-cleani` | **NFPA96HoodROI Studio** | Kitchen Hood Cleaning | [https://xvibelabs.com/tools/223-commercial-kitchen-hood-cleani/](https://xvibelabs.com/tools/223-commercial-kitchen-hood-cleani/) |
| `224-commercial-refrigeration-walk` | **ColdRackROI Studio** | Walk-In Refrigeration | [https://xvibelabs.com/tools/224-commercial-refrigeration-walk/](https://xvibelabs.com/tools/224-commercial-refrigeration-walk/) |
| `225-solar-panel-pigeon-critter` | **SolarGuardROI Studio** | Solar Critter Guard | [https://xvibelabs.com/tools/225-solar-panel-pigeon-critter/](https://xvibelabs.com/tools/225-solar-panel-pigeon-critter/) |
| `226-mobile-rig-welding-structural` | **RigWeldROI Studio** | Mobile Rig Welding | [https://xvibelabs.com/tools/226-mobile-rig-welding-structural/](https://xvibelabs.com/tools/226-mobile-rig-welding-structural/) |
| `227-terrazzo-marble-diamond-honing` | **TerrazzoHoneROI Studio** | Terrazzo Honing | [https://xvibelabs.com/tools/227-terrazzo-marble-diamond-honing/](https://xvibelabs.com/tools/227-terrazzo-marble-diamond-honing/) |
| `228-industrial-sandblasting-abrasi` | **BlastPotROI Studio** | Industrial Blasting | [https://xvibelabs.com/tools/228-industrial-sandblasting-abrasi/](https://xvibelabs.com/tools/228-industrial-sandblasting-abrasi/) |
| `229-acoustical-drop-ceiling-grid` | **ActGridROI Studio** | Acoustical Ceilings | [https://xvibelabs.com/tools/229-acoustical-drop-ceiling-grid/](https://xvibelabs.com/tools/229-acoustical-drop-ceiling-grid/) |
| `230-chain-link-fence-galvanized` | **FencePostROI Studio** | Chain Link Fencing | [https://xvibelabs.com/tools/230-chain-link-fence-galvanized/](https://xvibelabs.com/tools/230-chain-link-fence-galvanized/) |
| `231-well-pump-submersible-puller` | **WellHoistROI Studio** | Well Pump Service | [https://xvibelabs.com/tools/231-well-pump-submersible-puller/](https://xvibelabs.com/tools/231-well-pump-submersible-puller/) |
| `232-hydroseeding-tackifier-wood-fi` | **HydroMulchROI Studio** | Hydroseeding & Mulch | [https://xvibelabs.com/tools/232-hydroseeding-tackifier-wood-fi/](https://xvibelabs.com/tools/232-hydroseeding-tackifier-wood-fi/) |
| `233-low-voltage-landscape-lighting` | **BrassVoltROI Studio** | Landscape Lighting | [https://xvibelabs.com/tools/233-low-voltage-landscape-lighting/](https://xvibelabs.com/tools/233-low-voltage-landscape-lighting/) |
| `234-paver-patio-polymeric-sand` | **PaverSealROI Studio** | Paver Sealing | [https://xvibelabs.com/tools/234-paver-patio-polymeric-sand/](https://xvibelabs.com/tools/234-paver-patio-polymeric-sand/) |
| `235-tile-grout-steam-extraction` | **GroutSteamROI Studio** | Tile & Grout Steam | [https://xvibelabs.com/tools/235-tile-grout-steam-extraction/](https://xvibelabs.com/tools/235-tile-grout-steam-extraction/) |
| `236-snow-plowing-salt-brine` | **BrinePlowROI Studio** | Snow & Salt Brine | [https://xvibelabs.com/tools/236-snow-plowing-salt-brine/](https://xvibelabs.com/tools/236-snow-plowing-salt-brine/) |
| `237-duct-cleaning-negative-air` | **NegAirDuctROI Studio** | Negative Air Ducts | [https://xvibelabs.com/tools/237-duct-cleaning-negative-air/](https://xvibelabs.com/tools/237-duct-cleaning-negative-air/) |
| `238-awning-canopy-fabric-recover` | **AwningYardROI Studio** | Awning & Canopy | [https://xvibelabs.com/tools/238-awning-canopy-fabric-recover/](https://xvibelabs.com/tools/238-awning-canopy-fabric-recover/) |
| `239-tennis-pickleball-court-acryli` | **CourtCoatROI Studio** | Court Resurfacing | [https://xvibelabs.com/tools/239-tennis-pickleball-court-acryli/](https://xvibelabs.com/tools/239-tennis-pickleball-court-acryli/) |
| `240-restaurant-grease-trap-interce` | **FogTrapROI Studio** | Grease Trap Pumping | [https://xvibelabs.com/tools/240-restaurant-grease-trap-interce/](https://xvibelabs.com/tools/240-restaurant-grease-trap-interce/) |
| `241-seawall-bulkhead-vinyl-sheet` | **SeawallPileROI Studio** | Seawall Piling ROI | [https://xvibelabs.com/tools/241-seawall-bulkhead-vinyl-sheet/](https://xvibelabs.com/tools/241-seawall-bulkhead-vinyl-sheet/) |
| `242-flat-roof-tpo-membrane` | **TpoWeldROI Studio** | TPO Flat Roof ROI | [https://xvibelabs.com/tools/242-flat-roof-tpo-membrane/](https://xvibelabs.com/tools/242-flat-roof-tpo-membrane/) |
| `243-high-rise-window-cleaning` | **RopeDropROI Studio** | High-Rise Glass ROI | [https://xvibelabs.com/tools/243-high-rise-window-cleaning/](https://xvibelabs.com/tools/243-high-rise-window-cleaning/) |
| `244-loading-dock-leveler-hydraulic` | **DockLipROI Studio** | Dock Leveler ROI | [https://xvibelabs.com/tools/244-loading-dock-leveler-hydraulic/](https://xvibelabs.com/tools/244-loading-dock-leveler-hydraulic/) |
| `245-industrial-overhead-bridge-cra` | **HoistLoadROI Studio** | Bridge Crane ROI | [https://xvibelabs.com/tools/245-industrial-overhead-bridge-cra/](https://xvibelabs.com/tools/245-industrial-overhead-bridge-cra/) |
| `246-commercial-carpet-encapsulatio` | **CimexEncapROI Studio** | Carpet Encap ROI | [https://xvibelabs.com/tools/246-commercial-carpet-encapsulatio/](https://xvibelabs.com/tools/246-commercial-carpet-encapsulatio/) |
| `247-mobile-forklift-propane-batter` | **ForkliftPmROI Studio** | Forklift PM ROI | [https://xvibelabs.com/tools/247-mobile-forklift-propane-batter/](https://xvibelabs.com/tools/247-mobile-forklift-propane-batter/) |
| `248-bowling-alley-lane-oiling` | **LaneOilROI Studio** | Bowling Lane ROI | [https://xvibelabs.com/tools/248-bowling-alley-lane-oiling/](https://xvibelabs.com/tools/248-bowling-alley-lane-oiling/) |
| `249-rodent-bait-station-pest` | **BaitRouteROI Studio** | Rodent IPM ROI | [https://xvibelabs.com/tools/249-rodent-bait-station-pest/](https://xvibelabs.com/tools/249-rodent-bait-station-pest/) |
| `250-piano-tuning-grand-upright` | **PitchTuneROI Studio** | Piano Tech ROI | [https://xvibelabs.com/tools/250-piano-tuning-grand-upright/](https://xvibelabs.com/tools/250-piano-tuning-grand-upright/) |
| `251-aquarium-saltwater-reef-coral` | **ReefRouteROI Studio** | Reef Route ROI | [https://xvibelabs.com/tools/251-aquarium-saltwater-reef-coral/](https://xvibelabs.com/tools/251-aquarium-saltwater-reef-coral/) |
| `252-golf-course-turf-irrigation` | **TurfRotorROI Studio** | Golf Turf ROI | [https://xvibelabs.com/tools/252-golf-course-turf-irrigation/](https://xvibelabs.com/tools/252-golf-course-turf-irrigation/) |
| `253-dryer-vent-cleaning-pricing` | **LintFlowROI Studio** | Dryer Vent ROI | [https://xvibelabs.com/tools/253-dryer-vent-cleaning-pricing/](https://xvibelabs.com/tools/253-dryer-vent-cleaning-pricing/) |
| `254-commercial-espresso-machine-pm` | **GroupheadROI Studio** | Espresso PM ROI | [https://xvibelabs.com/tools/254-commercial-espresso-machine-pm/](https://xvibelabs.com/tools/254-commercial-espresso-machine-pm/) |
| `255-compressed-air-leak-audit` | **CfmLeakROI Studio** | Air Leak Audit ROI | [https://xvibelabs.com/tools/255-compressed-air-leak-audit/](https://xvibelabs.com/tools/255-compressed-air-leak-audit/) |
| `256-bakery-deck-oven-steam` | **HearthSteamROI Studio** | Deck Oven PM ROI | [https://xvibelabs.com/tools/256-bakery-deck-oven-steam/](https://xvibelabs.com/tools/256-bakery-deck-oven-steam/) |
| `257-hull-cleaning-diver-pricing` | **HullDiveROI Studio** | Hull Diver ROI | [https://xvibelabs.com/tools/257-hull-cleaning-diver-pricing/](https://xvibelabs.com/tools/257-hull-cleaning-diver-pricing/) |
