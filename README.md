https://stripe.com/in?utm_source
sign-up / login
open dashboard

go to setting and developers
api keys 

Restricted keys: xyz

Standard keys
Publishable key: xyz
Secret key: xyz

stripe.exe install - https://docs.stripe.com/stripe-cli/install?install-method=windows
open cmd:stripe listen --forward-to localhost:8080/webhook/stripe

👉 [https://stripe.com](https://stripe.com)



Database

CREATE DATABASE stripe_db;
USE stripe_db;

CREATE TABLE payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id VARCHAR(100),
    amount DOUBLE,
    currency VARCHAR(10),
    status VARCHAR(50),
    payment_intent_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

