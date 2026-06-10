CREATE TABLE Cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(20),
    email VARCHAR(100)
);

CREATE TABLE Veiculo (
    id_veiculo INT AUTO_INCREMENT PRIMARY KEY,
    modelo VARCHAR(50) NOT NULL,
    marca VARCHAR(50),
    placa VARCHAR(10) UNIQUE NOT NULL,
    valor_diaria DECIMAL(10,2),
    status VARCHAR(20)
);

CREATE TABLE Funcionario (
    id_funcionario INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cargo VARCHAR(50)
);

CREATE TABLE Reserva (
    id_reserva INT AUTO_INCREMENT PRIMARY KEY,
    data_reserva DATE,

    id_cliente INT,
    id_veiculo INT,

    FOREIGN KEY (id_cliente)
        REFERENCES Cliente(id_cliente),

    FOREIGN KEY (id_veiculo)
        REFERENCES Veiculo(id_veiculo)
);

CREATE TABLE Contrato (
    id_contrato INT AUTO_INCREMENT PRIMARY KEY,
    data_inicio DATE,
    data_fim DATE,
    valor_total DECIMAL(10,2),

    id_cliente INT,
    id_veiculo INT,
    id_funcionario INT,

    FOREIGN KEY (id_cliente)
        REFERENCES Cliente(id_cliente),

    FOREIGN KEY (id_veiculo)
        REFERENCES Veiculo(id_veiculo),

    FOREIGN KEY (id_funcionario)
        REFERENCES Funcionario(id_funcionario)
);

CREATE TABLE Pagamento (
    id_pagamento INT AUTO_INCREMENT PRIMARY KEY,
    valor DECIMAL(10,2),
    data_pagamento DATE,
    metodo VARCHAR(30),

    id_contrato INT,

    FOREIGN KEY (id_contrato)
        REFERENCES Contrato(id_contrato)
);

CREATE VIEW vw_veiculos_disponiveis AS
SELECT *
FROM Veiculo
WHERE status = 'Disponível';

INSERT INTO Cliente (nome, cpf, telefone, email)
VALUES
('João Silva','12345678900','85999999999','joao@email.com'),
('Maria Souza','98765432100','85888888888','maria@email.com'),
('Pedro Santos','11122233344','85777777777','pedro@email.com'),
('Ana Costa','55566677788','85666666666','ana@email.com'),
('Lucas Oliveira','99988877766','85555555555','lucas@email.com');

INSERT INTO Veiculo
(modelo, marca, placa, valor_diaria, status)
VALUES
('Corolla','Toyota','ABC1234',150,'Disponível'),
('HB20','Hyundai','XYZ5678',120,'Disponível'),
('Civic','Honda','DEF4321',180,'Alugado'),
('Onix','Chevrolet','GHI5678',110,'Disponível'),
('Compass','Jeep','JKL9876',250,'Alugado');

INSERT INTO Funcionario (nome,cargo)
VALUES
('Carlos Lima','Gerente'),
('Fernanda Alves','Atendente'),
('Bruno Rocha','Supervisor');

INSERT INTO Reserva
(data_reserva,id_cliente,id_veiculo)
VALUES
('2026-06-01',1,1),
('2026-06-02',2,2),
('2026-06-03',3,4);

INSERT INTO Contrato
(data_inicio,data_fim,valor_total,id_cliente,id_veiculo,id_funcionario)
VALUES
('2026-06-10','2026-06-15',750,1,1,1),
('2026-06-12','2026-06-16',720,2,3,2),
('2026-06-14','2026-06-18',1000,4,5,3);

INSERT INTO Pagamento
(valor,data_pagamento,metodo,id_contrato)
VALUES
(750,'2026-06-10','Cartão',1),
(720,'2026-06-12','Pix',2),
(1000,'2026-06-14','Dinheiro',3);

UPDATE Veiculo
SET status = 'Alugado'
WHERE id_veiculo = 1;

SELECT * FROM vw_veiculos_disponiveis;
