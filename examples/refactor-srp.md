# Exemplo: Refatoração SRP (Single Responsibility Principle)

## Cenário

Uma classe `OrderService` que gerencia pedidos, pagamentos e notificações ao mesmo tempo.

## Trigger

> "Refatore OrderService aplicando o princípio de responsabilidade única"

## Antes

```typescript
class OrderService {
  async createOrder(items: Item[], userId: string) {
    const order = { id: uuid(), items, userId, total: items.reduce((s, i) => s + i.price, 0) };
    await db.orders.insert(order);
    
    // Pagamento (responsabilidade diferente)
    const payment = await stripe.charges.create({ amount: order.total, currency: 'brl' });
    await db.payments.insert({ orderId: order.id, stripeId: payment.id });
    
    // Notificação (responsabilidade diferente)
    await sendEmail(userId, `Pedido ${order.id} criado com sucesso`);
    await sendPush(userId, `Novo pedido: R$${order.total}`);
    
    return order;
  }
  
  async refundOrder(orderId: string) {
    const order = await db.orders.findById(orderId);
    await stripe.refunds.create({ charge: order.paymentId });
    await sendEmail(order.userId, `Reembolso do pedido ${orderId} processado`);
    await db.orders.update(orderId, { status: 'refunded' });
  }
}
```

## Depois

```typescript
// Responsabilidade: apenas persistência de pedidos
class OrderRepository {
  async create(items: Item[], userId: string): Promise<Order> {
    const order = { id: uuid(), items, userId, total: items.reduce((s, i) => s + i.price, 0) };
    await db.orders.insert(order);
    return order;
  }
  
  async findById(id: string): Promise<Order> {
    return db.orders.findById(id);
  }
  
  async updateStatus(id: string, status: OrderStatus): Promise<void> {
    await db.orders.update(id, { status });
  }
}

// Responsabilidade: apenas pagamentos
class PaymentService {
  async charge(orderId: string, amount: number): Promise<string> {
    const payment = await stripe.charges.create({ amount, currency: 'brl' });
    await db.payments.insert({ orderId, stripeId: payment.id });
    return payment.id;
  }
  
  async refund(paymentId: string): Promise<void> {
    await stripe.refunds.create({ charge: paymentId });
  }
}

// Responsabilidade: apenas notificações
class OrderNotificationService {
  async notifyCreated(userId: string, order: Order): Promise<void> {
    await sendEmail(userId, `Pedido ${order.id} criado com sucesso`);
    await sendPush(userId, `Novo pedido: R$${order.total}`);
  }
  
  async notifyRefunded(userId: string, orderId: string): Promise<void> {
    await sendEmail(userId, `Reembolso do pedido ${orderId} processado`);
  }
}

// Orquestrador que compõe as responsabilidades
class OrderService {
  constructor(
    private orders: OrderRepository,
    private payments: PaymentService,
    private notifications: OrderNotificationService,
  ) {}
  
  async createOrder(items: Item[], userId: string): Promise<Order> {
    const order = await this.orders.create(items, userId);
    await this.payments.charge(order.id, order.total);
    await this.notifications.notifyCreated(userId, order);
    return order;
  }
  
  async refundOrder(orderId: string): Promise<void> {
    const order = await this.orders.findById(orderId);
    await this.payments.refund(order.paymentId);
    await this.orders.updateStatus(orderId, 'refunded');
    await this.notifications.notifyRefunded(order.userId, orderId);
  }
}
```

## Princípio Aplicado

**S — Single Responsibility**: Cada classe agora tem uma única razão para mudar:
- `OrderRepository` muda apenas se a persistência mudar
- `PaymentService` muda apenas se a lógica de pagamento mudar
- `OrderNotificationService` muda apenas se as notificações mudarem
- `OrderService` é apenas um orquestrador fino
