# Global POS System

![Restaurant order flow from table to kitchen and payment](assets/readme/pos-hero.svg)

> Run restaurant service across dine-in, online, delivery, and multi-location operations.

Global POS is a configurable restaurant point-of-sale platform. Its modules cover table service, orders, menus, inventory, kitchen display, payments, cash handling, loyalty, staffing, reporting, and integrations.

## Core workflows

- Manage tables, orders, checks, and receipts
- Route orders to kitchen stations and track preparation
- Configure menus, availability, promotions, and inventory
- Handle payments, refunds, cash shifts, and reconciliation
- Support multiple stores, roles, languages, and order channels

The live demo and environment-specific setup are documented in the repository. Never commit production credentials.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
