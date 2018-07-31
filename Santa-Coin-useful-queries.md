This is a list of useful Queries for getting data realted to Santarcangelo Festival 2018

Setup
```ruby
santarcangelo = Group.find ID
santacoin = Currency.find ID
# To avoid database logs
old_logger = ActiveRecord::Base.logger
ActiveRecord::Base.logger = nil
```

Total # of Sellers (used also for other roles)
```ruby
Membership.where(group: santarcangelo, role: 'editor').count
```

\# of SC Wallets with at least 1 transaction (including sellers’ and issuer’s wallets)
```ruby
Wallet.where(currency: santacoin).select{|wallet| wallet.transactions.count > 0}.count
```

Total # of SC transactions
```ruby
Transaction.select {|t| t.to_wallet.currency == santacoin}.count
```

Total SC amount exchanged
```ruby
Transaction.select {|t| t.to_wallet.currency == santacoin}.map(&:amount).reduce(&:+).to_f
```