CREATE DATABASE Empresa;

USE Empresa;

CREATE TABLE Cliente (
    id_cliente INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100),
    cpf VARCHAR(14) UNIQUE,
    telefone VARCHAR(20),
    email VARCHAR(100)
);

CREATE TABLE Funcionario (
    id_funcionario INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100),
    cargo VARCHAR(50),
    salario DECIMAL(10,2)
);

CREATE TABLE Produto (
    id_produto INT PRIMARY KEY AUTO_INCREMENT,
    descricao VARCHAR(100),
    preco DECIMAL(10,2),
    estoque INT
);

CREATE TABLE Pedido (
    id_pedido INT PRIMARY KEY AUTO_INCREMENT,
    data_pedido DATE,
    id_cliente INT,
    id_funcionario INT,

    FOREIGN KEY (id_cliente)
        REFERENCES Cliente(id_cliente),

    FOREIGN KEY (id_funcionario)
        REFERENCES Funcionario(id_funcionario)
);

CREATE TABLE Item_Pedido (
    id_item INT PRIMARY KEY AUTO_INCREMENT,
    id_pedido INT,
    id_produto INT,
    quantidade INT,
    valor_unitario DECIMAL(10,2),

    FOREIGN KEY (id_pedido)
        REFERENCES Pedido(id_pedido),

    FOREIGN KEY (id_produto)
        REFERENCES Produto(id_produto)
);
INSERT INTO Cliente (nome, cpf, telefone, email)
VALUES
('João Silva','111.111.111-11','41999999999','joao@email.com'),
('Maria Souza','222.222.222-22','41988888888','maria@email.com');

INSERT INTO Funcionario (nome,cargo,salario)
VALUES
('Carlos','Vendedor',3000.00),
('Ana','Gerente',6000.00);

INSERT INTO Produto (descricao,preco,estoque)
VALUES
('Notebook',3500.00,10),
('Mouse',80.00,100),
('Teclado',150.00,50);

INSERT INTO Pedido (data_pedido,id_cliente,id_funcionario)
VALUES
('2026-07-27',1,1);

INSERT INTO Item_Pedido (id_pedido,id_produto,quantidade,valor_unitario)
VALUES
(1,1,1,3500.00),
(1,2,2,80.00);

