
ENTIDADE (ORDER):
package com.bn.crud.models;

import jakarta.persistence.*;

// Define que esta classe será mapeada como uma entidade do JPA (vai virar uma tabela no BD)
@Entity
// Nome da tabela no banco de dados que será criada ou usada
@Table(name = "TBL_ORDER")
public class Order {

    // Identificador único da entidade (chave primária)
    @Id
    // Define que o ID será gerado automaticamente pelo banco (auto-incremento)
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Colunas simples da tabela
    private String address;
    private Double latitude;
    private Double longitude;

    // Construtor vazio (obrigatório pelo JPA)
    public Order(){
    }

    // Getters e Setters: permitem acessar e modificar os atributos de forma controlada
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }

    public Double getLatitude() {
        return latitude;
    }

    public void setLatitude(Double latitude) {
        this.latitude = latitude;
    }

    public Double getLongitude() {
        return longitude;
    }

    public void setLongitude(Double longitude) {
        this.longitude = longitude;
    }


//    Resumo das partes essenciais
//
//    @Entity → transforma a classe em uma entidade JPA que será persistida no banco.
//
//    @Table(name = "TBL_ORDER") → define o nome da tabela no banco.
//
//    @Id → identifica o atributo que será a chave primária.
//
//    @GeneratedValue(strategy = GenerationType.IDENTITY) → deixa o banco gerar o ID automaticamente (auto-incremento).
//
//    Atributos (address, latitude, longitude) → são as colunas da tabela.
//
//    Construtor vazio → obrigatório para o JPA conseguir instanciar a classe.
//
//    Getters e Setters → encapsulam os atributos, mantendo boas práticas de orientação a objetos.
}




-------------------------------------------------------------------------------------------------


ENTIDADE PRODUTO:
 package com.bn.crud.models;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Double price;
    private String description;

    public Product(){
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Double getPrice() {
        return price;
    }

    public void setPrice(Double price) {
        this.price = price;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}


----------------------------------------------------------------------------------------------------

REPOSITORIO ORDER:
 package com.bn.crud.repositories;

import com.bn.crud.models.Order;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository  extends JpaRepository< Order, Long> {
}


--------------------------------------------------------------------------------------------------------



 SERVICE ORDER:
package com.bn.crud.services;


import com.bn.crud.models.Order;
import com.bn.crud.repositories.OrderRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> listar(){
        return  orderRepository.findAll();
    }

    public Order criarOrder(Order order){
        return  orderRepository.save(order);
    }
}




-----------------------------------------------------------------------------------------

 CONTROLLER ORDER:
 package com.bn.crud.controllers;

import com.bn.crud.models.Order;
import com.bn.crud.services.OrderService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping(path = "/orders")
public class OrderController {


    @Autowired
    private OrderService orderService;


    @GetMapping
    public List<Order> findAll(){
        return orderService.listar();
    }

    @PostMapping
    public Order criar( @RequestBody Order order){
        return orderService.criarOrder(order);
    }

}