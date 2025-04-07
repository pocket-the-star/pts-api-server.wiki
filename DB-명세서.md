# 데이터베이스 스키마

이 문서는 아이돌, 아티스트, 상품, 주문 등 다양한 도메인의 테이블을 생성하는 SQL 스크립트를 설명과 함께 제공합니다. 각 테이블은 외래 키 제약 조건에 따라 순서대로 생성되어야 합니다.

- ERD
    
![pts-erd](https://github.com/user-attachments/assets/e8893a07-9878-4161-b02b-4999c70fd94e)

## 테이블 생성 순서 및 SQL 구문

### 1. `idols` 테이블
아이돌 정보를 저장하는 테이블입니다. 이후 아티스트 테이블에서 참조합니다.

```sql
CREATE TABLE idols (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    UNIQUE KEY uk_idol_name (name)
);
```

### 2. `artists` 테이블
아티스트 정보를 저장하며, 각 아티스트는 특정 아이돌에 속합니다. 아이돌 테이블의 `id`를 외래 키로 사용합니다.

```sql
CREATE TABLE artists (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    idol_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    UNIQUE KEY uk_artist_idol_name (idol_id, name),
    FOREIGN KEY (idol_id) REFERENCES idols(id)
);
```

### 3. `categories` 테이블
카테고리 정보를 저장합니다. 서브카테고리 테이블에서 참조합니다.

```sql
CREATE TABLE categories (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP
);
```

### 4. `sub_categories` 테이블
카테고리에 속하는 서브카테고리를 저장합니다. `category_id` 필드를 통해 상위 카테고리를 참조합니다.

```sql
CREATE TABLE sub_categories (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category_id BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id),
    INDEX idx_category_id (category_id)
);
```

### 5. `users` 테이블
사용자 정보를 저장합니다. 다른 테이블(예: 로컬 계정, 사용자 정보, 피드 등)에서 참조됩니다.

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nickname VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP
);
```

### 6. `local_accounts` 테이블
로컬 계정 정보를 저장하며, `users` 테이블의 `id`를 외래 키로 사용합니다.

```sql
CREATE TABLE local_accounts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    email VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE KEY uk_email (email)
);
```

### 7. `user_infos` 테이블
사용자 상세 정보를 저장하며, 사용자 테이블을 참조합니다.

```sql
CREATE TABLE user_infos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    address TEXT,
    extra_info JSON,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 8. `feeds` 테이블
사용자가 작성한 피드(게시글)를 저장합니다. 피드 작성자는 `users` 테이블의 `id`를 참조합니다.

```sql
CREATE TABLE feeds (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 9. `feed_images` 테이블
피드에 첨부된 이미지 정보를 저장합니다. 각 이미지 데이터는 특정 피드를 참조합니다.

```sql
CREATE TABLE feed_images (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    feed_id BIGINT NOT NULL,
    image_url TEXT NOT NULL,
    sort_order INT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (feed_id) REFERENCES feeds(id)
);
```

### 10. `products` 테이블
상품 정보를 저장합니다. 각 상품은 특정 서브카테고리와 아티스트에 속합니다.

```sql
CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    sub_category_id BIGINT NOT NULL,
    artist_id BIGINT NOT NULL,
    max_sell_price DECIMAL(10,2),
    min_buy_price DECIMAL(10,2),
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (sub_category_id) REFERENCES sub_categories(id),
    FOREIGN KEY (artist_id) REFERENCES artists(id)
);
```

### 11. `product_images` 테이블
상품에 첨부된 이미지 정보를 저장합니다. 각 이미지 데이터는 특정 상품을 참조합니다.

```sql
CREATE TABLE product_images (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    image_url TEXT NOT NULL,
    sort_order INT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### 12. `orders` 테이블
주문 정보를 저장합니다. 주문은 특정 피드와 구매자(`users` 테이블)를 참조합니다.

```sql
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    feed_id BIGINT NOT NULL,
    buyer_id BIGINT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (feed_id) REFERENCES feeds(id),
    FOREIGN KEY (buyer_id) REFERENCES users(id)
);
```

### 13. `shipping` 테이블
주문 배송 정보를 저장합니다. 각 배송 정보는 주문 테이블의 `id`를 참조합니다.

```sql
CREATE TABLE shipping (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    tracking_number VARCHAR(100),
    carrier VARCHAR(100),
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id)
);
```

### 14. `product_likes` 테이블
상품 좋아요 정보를 저장하며, 각 좋아요는 특정 상품과 사용자(`users` 테이블)를 참조합니다.

```sql
CREATE TABLE product_likes (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE KEY uk_product_user (product_id, user_id)
);
```

### 15. `product_like_counts` 테이블
상품의 좋아요 개수를 저장합니다. 각 행은 상품 테이블의 `id`를 외래 키로 사용합니다.

```sql
CREATE TABLE product_like_counts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    deleted_at TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id),
    UNIQUE KEY uk_product (product_id)
);
```

### 16. `outbox` 테이블
비동기 이벤트 처리를 위한 Outbox 패턴을 구현하는 테이블입니다. 별도의 외래 키 관계 없이 이벤트 관련 정보를 저장합니다.

```sql
CREATE TABLE outbox (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    event_type VARCHAR(255) NOT NULL,
    payload JSON NOT NULL,
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    processed_at TIMESTAMP
);
```

---