# data-structure
**QUESTION 1 :Write a program to implement singly linked list as an ADT that supports the following operations: i. ii. iii. iv. vi. Insert an element x at the beginning of the singly linked list, Insert an element x at ith position in the singly linked list ,Remove an element from the beginning of the doubly linked list,  Remove an element from ith position in the singly linked list. Search for an element x in the singly linked list and return its pointer**



#include <iostream>
using namespace std;

class LinkedList {

    struct Node {
        int data;
        Node* next;
    };

    Node* head;

    public:

    LinkedList() {
        head = NULL;
    }

    // Insert element at beginning
    void push_front(int x) {
        Node* newNode = new Node;
        newNode->data = x;
        newNode->next = head;
        head = newNode;
    }

    // Insert element at end
    void push_back(int x) {
        Node* newNode = new Node;
        newNode->data = x;
        newNode->next = NULL;

        if (head == NULL) {
            head = newNode;
            return;
        }

        Node* temp = head;
        while (temp->next != NULL) {
            temp = temp->next;
        }

        temp->next = newNode;
    }

    // Remove element from beginning
    void pop_front() {
        if (head == NULL) {
            cout << "List is empty\n";
            return;
        }

        Node* temp = head;
        head = head->next;
        delete temp;
    }

    // Remove element from end
    void pop_back() {
        if (head == NULL) {
            cout << "List is empty\n";
            return;
        }

        if (head->next == NULL) {
            delete head;
            head = NULL;
            return;
        }

        Node* temp = head;

        while (temp->next->next != NULL) {
            temp = temp->next;
        }

        delete temp->next;
        temp->next = NULL;
    }

    // Search for an element
    Node* search(int x) {
        Node* temp = head;

        while (temp != NULL) {
            if (temp->data == x) {
                return temp;
            }
            temp = temp->next;
        }

        return NULL;
    }

    // Display linked list
    void display() {
        Node* temp = head;

        if (head == NULL) {
            cout << "List is empty\n";
            return;
        }

        while (temp != NULL) {
            cout << temp->data << " -> ";
            temp = temp->next;
        }

        cout << "NULL\n";
    }
};

int main() {

    LinkedList l;

    l.push_front(20);
    l.push_front(10);
    l.push_back(30);
    l.push_back(40);

    cout << "Linked List: ";
    l.display();

    l.pop_front();
    cout << "After pop_front: ";
    l.display();

    l.pop_back();
    cout << "After pop_back: ";
    l.display();

    int x = 30;

    if (l.search(x) != NULL) {
        cout << x << " found in the list\n";
    }
    else {
        cout << x << " not found in the list\n";
    }

    return 0;
}


**OUTPUT**
<img width="552" height="257" alt="image" src="https://github.com/user-attachments/assets/6136543b-625d-42c5-b0fb-997a553d6537" />

**QUESTION 2: Write a program to implement doubly linked list as an ADT that supports the following operations: i. ii. iii. iv. Insert an element x at the beginning of the doubly linked list Insert an element x at the end of the doubly linked list Remove an element from the beginning of the doubly linked list Remove an element from the end of the doubly linked list**


#include <iostream>
using namespace std;

class DoublyLinkedList {

    struct Node {
        int data;
        Node* prev;
        Node* next;
    };

    Node* head;
    Node* tail;

public:

    DoublyLinkedList() {
        head = tail = NULL;
    }

    void insertBegin(int x) {
        Node* n = new Node{x, NULL, head};

        if (!head)
            head = tail = n;
        else {
            head->prev = n;
            head = n;
        }
    }

    void insertEnd(int x) {
        Node* n = new Node{x, tail, NULL};

        if (!tail)
            head = tail = n;
        else {
            tail->next = n;
            tail = n;
        }
    }

    void deleteBegin() {
        if (!head) {
            cout << "List is empty\n";
            return;
        }

        Node* temp = head;

        head = head->next;

        if (head)
            head->prev = NULL;
        else
            tail = NULL;

        delete temp;
    }

    void deleteEnd() {
        if (!tail) {
            cout << "List is empty\n";
            return;
        }

        Node* temp = tail;

        tail = tail->prev;

        if (tail)
            tail->next = NULL;
        else
            head = NULL;

        delete temp;
    }

    void display() {
        Node* temp = head;

        while (temp) {
            cout << temp->data << " <-> ";
            temp = temp->next;
        }

        cout << "NULL\n";
    }
};

int main() { 

    DoublyLinkedList d;

    d.insertBegin(10);
    d.insertBegin(20);
    d.insertEnd(30);

    cout << "List: ";
    d.display();

    d.deleteBegin();
    cout << "After deleting beginning: ";
    d.display();

    d.deleteEnd();
    cout << "After deleting end: ";
    d.display();

    return 0;
}

*OUTPUT*
<img width="625" height="290" alt="image" src="https://github.com/user-attachments/assets/90f4b7bb-7170-4484-9d7e-878848d5ca26" />

**QUESTION 3:Write a program to implement circular linked list as an ADT which supports the following operations: i.Insert an element x in the list ii.Remove an element from the list iii.Search for an element x in the list and return its pointer**


#include <iostream>
using namespace std;

class CircularLinkedList {

    struct Node {
        int data;
        Node* next;
    };

    Node* head;

public:

    CircularLinkedList() {
        head = NULL;
    }

    void insert(int x) {
        Node* n = new Node{x, NULL};

        if (!head) {
            head = n;
            n->next = head;
            return;
        }

        Node* temp = head;

        while (temp->next != head)
            temp = temp->next;

        temp->next = n;
        n->next = head;
    }

    void remove(int x) {
        if (!head) {
            cout << "List is empty\n";
            return;
        }

        Node* temp = head;
        Node* prev = NULL;

        do {
            if (temp->data == x) {
                if (temp == head) {
                    if (head->next == head) {
                        head = NULL;
                    } else {
                        Node* last = head;

                        while (last->next != head)
                            last = last->next;

                        head = head->next;
                        last->next = head;
                    }
                } else {
                    prev->next = temp->next;
                }

                delete temp;
                return;
            }

            prev = temp;
            temp = temp->next;

        } while (temp != head);

        cout << "Element not found\n";
    }

    Node* search(int x) {
        if (!head) return NULL;

        Node* temp = head;

        do {
            if (temp->data == x)
                return temp;

            temp = temp->next;

        } while (temp != head);

        return NULL;
    }

    void display() {
        if (!head) {
            cout << "List is empty\n";
            return;
        }

        Node* temp = head;

        do {
            cout << temp->data << " -> ";
            temp = temp->next;
        } while (temp != head);

        cout << "(Head)\n";
    }
};

int main() {

    CircularLinkedList c;

    c.insert(10);
    c.insert(20);
    c.insert(30);

    c.display();

    c.remove(20);
    c.display();

    cout << "Search 30: "
         << (c.search(30) ? "Found" : "Not Found");

    return 0;
}

**OUTPUT**
<img width="360" height="213" alt="image" src="https://github.com/user-attachments/assets/ec725416-ada2-4895-b2c6-2abb8ad46f1f" />

**QUESTION 4:Implement Stack as an ADT and use it to evaluate a prefix/postfix expression.**


#include <iostream>
#include <stack>
#include <sstream>
#include <vector>
#include <cmath>
using namespace std;

double calculate(double a, double b, char op) {

    switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        case '/': return a / b;
        case '^': return pow(a, b);
    }
    return 0;
}


bool isOperator(string s) {

    return s.size() == 1 &&
           string("+-*/^").find(s[0]) != string::npos;
}

// Postfix evaluation
double postfix(string exp) {

    stack<double> s;
    stringstream ss(exp);
    string token;

    while (ss >> token) {
        if (isOperator(token)) {
            double b = s.top(); s.pop();
            double a = s.top(); s.pop();

            s.push(calculate(a, b, token[0]));
        } else {
            s.push(stod(token));
        }
    }

    return s.top();
}

// Prefix evaluation
double prefix(string exp) {

    stack<double> s;
    stringstream ss(exp);
    string token;
    vector<string> v;

    while (ss >> token)
        v.push_back(token);

    for (int i = (int)v.size() - 1; i >= 0; i--) {
        token = v[i];

        if (isOperator(token)) {
            double a = s.top(); s.pop();
            double b = s.top(); s.pop();

            s.push(calculate(a, b, token[0]));
        } else {
            s.push(stod(token));
        }
    }

    return s.top();
}

int main() {

    string post = "2 3 + 4 *";
    string pre = "* + 2 3 4";

    cout << "Postfix Result: "
         << postfix(post) << endl;

    cout << "Prefix Result: "
         << prefix(pre) << endl;

    return 0;
}

**OUTPUT**
<img width="411" height="212" alt="image" src="https://github.com/user-attachments/assets/ef048f3b-36fb-4c64-a1c7-7fbbc36bccbd" />

**QUESTION 5:Implement Queue as an ADT.**


#include <iostream>
using namespace std;

class Queue {

    int arr[100];
    int front, rear;

public:

    Queue() {
        front = 0;
        rear = -1;
    }

    bool isEmpty() {
        return rear < front;
    }

    bool isFull() {
        return rear == 99;
    }

    void enqueue(int x) {
        if (isFull()) {
            cout << "Queue is full\n";
            return;
        }

        arr[++rear] = x;
    }

    void dequeue() {
        if (isEmpty()) {
            cout << "Queue is empty\n";
            return;
        }

        cout << "Deleted: " << arr[front++] << endl;

        if (front > rear) {
            front = 0;
            rear = -1;
        }
    }

    void peek() {
        if (isEmpty())
            cout << "Queue is empty\n";
        else
            cout << "Front: " << arr[front] << endl;
    }

    void display() {
        if (isEmpty()) {
            cout << "Queue is empty\n";
            return;
        }

        for (int i = front; i <= rear; i++)
            cout << arr[i] << " ";

        cout << endl;
    }
};

int main() {

    Queue q;

    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);

    cout << "Queue: ";
    q.display();

    q.dequeue();

    q.peek();

    cout << "Queue after deletion: ";
    q.display();

    return 0;
}

**OUTPUT**
<img width="581" height="372" alt="image" src="https://github.com/user-attachments/assets/c435b131-ea7a-42b5-a996-fcabb7decfb6" />

**QUESTION 6:Write a program to implement Binary Search Tree as an ADT which supports the following operations: i.Insert an element x ii.Delete an element x iii.Search for an element x in the BST  iv.Display the elements of the BST in preorder, inorder, and postorder traversal**


#include <iostream>
using namespace std;

class BST {

    struct Node {
        int data;
        Node* left;
        Node* right;

        Node(int x) {
            data = x;
            left = right = NULL;
        }
    };

    Node* root;

    Node* insert(Node* r, int x) {
        if (!r) return new Node(x);

        if (x < r->data)
            r->left = insert(r->left, x);
        else if (x > r->data)
            r->right = insert(r->right, x);

        return r;
    }

    Node* search(Node* r, int x) {
        if (!r || r->data == x)
            return r;

        if (x < r->data)
            return search(r->left, x);

        return search(r->right, x);
    }

    Node* findMin(Node* r) {
        while (r->left)
            r = r->left;

        return r;
    }

    Node* deleteNode(Node* r, int x) {
        if (!r) return NULL;

        if (x < r->data)
            r->left = deleteNode(r->left, x);

        else if (x > r->data)
            r->right = deleteNode(r->right, x);

        else {
            if (!r->left) {
                Node* temp = r->right;
                delete r;
                return temp;
            }

            if (!r->right) {
                Node* temp = r->left;
                delete r;
                return temp;
            }

            Node* temp = findMin(r->right);
            r->data = temp->data;
            r->right = deleteNode(r->right, temp->data);
        }

        return r;
    }

    void inorder(Node* r) {
        if (r) {
            inorder(r->left);
            cout << r->data << " ";
            inorder(r->right);
        }
    }

    void preorder(Node* r) {
        if (r) {
            cout << r->data << " ";
            preorder(r->left);
            preorder(r->right);
        }
    }

    void postorder(Node* r) {
        if (r) {
            postorder(r->left);
            postorder(r->right);
            cout << r->data << " ";
        }
    }

public:

    BST() {
        root = NULL;
    }

    void insert(int x) {
        root = insert(root, x);
    }

    void deleteElement(int x) {
        root = deleteNode(root, x);
    }

    bool search(int x) {
        return search(root, x) != NULL;
    }

    void displayInorder() {
        inorder(root);
        cout << endl;
    }

    void displayPreorder() {
        preorder(root);
        cout << endl;
    }

    void displayPostorder() {
        postorder(root);
        cout << endl;
    }
};

int main() {

    BST tree;

    tree.insert(50);
    tree.insert(30);
    tree.insert(70);
    tree.insert(20);
    tree.insert(40);
    tree.insert(60);
    tree.insert(80);

    cout << "Inorder: ";
    tree.displayInorder();

    cout << "Preorder: ";
    tree.displayPreorder();

    cout << "Postorder: ";
    tree.displayPostorder();

    cout << "Search 40: "
         << (tree.search(40) ? "Found" : "Not Found")
         << endl;

    tree.deleteElement(30);

    cout << "After deletion: ";
    tree.displayInorder();

    return 0;
}

**OUTPUT**
<img width="472" height="277" alt="image" src="https://github.com/user-attachments/assets/1364b926-2690-40d4-99d2-55d30f72bb47" />

**QUESTION 7:Write a program to implement insert and search operation in AVL trees.**


#include <iostream>
#include <algorithm>
using namespace std;

class AVLTree {

    struct Node {
        int data;
        int height;
        Node* left;
        Node* right;

        Node(int x) {
            data = x;
            height = 1;
            left = right = NULL;
        }
    };

    Node* root;

    int height(Node* n) {
        return n ? n->height : 0;
    }

    int balance(Node* n) {
        if (!n) return 0;

        return height(n->left) - height(n->right);
    }

    Node* rightRotate(Node* y) {
        Node* x = y->left;
        Node* t = x->right;

        x->right = y;
        y->left = t;

        y->height = 1 + max(height(y->left),
                            height(y->right));

        x->height = 1 + max(height(x->left),
                            height(x->right));

        return x;
    }

    Node* leftRotate(Node* x) {
        Node* y = x->right;
        Node* t = y->left;

        y->left = x;
        x->right = t;

        x->height = 1 + max(height(x->left),
                            height(x->right));

        y->height = 1 + max(height(y->left),
                            height(y->right));

        return y;
    }

    Node* insert(Node* node, int x) {
        if (!node)
            return new Node(x);

        if (x < node->data)
            node->left = insert(node->left, x);

        else if (x > node->data)
            node->right = insert(node->right, x);

        else
            return node;

        node->height = 1 + max(height(node->left),
                               height(node->right));

        int b = balance(node);

        // LL Case
        if (b > 1 && x < node->left->data)
            return rightRotate(node);

        // RR Case
        if (b < -1 && x > node->right->data)
            return leftRotate(node);

        // LR Case
        if (b > 1 && x > node->left->data) {
            node->left = leftRotate(node->left);
            return rightRotate(node);
        }

        // RL Case
        if (b < -1 && x < node->right->data) {
            node->right = rightRotate(node->right);
            return leftRotate(node);
        }

        return node;
    }

    Node* search(Node* node, int x) {
        if (!node || node->data == x)
            return node;

        if (x < node->data)
            return search(node->left, x);

        return search(node->right, x);
    }

    void inorder(Node* node) {
        if (node) {
            inorder(node->left);
            cout << node->data << " ";
            inorder(node->right);
        }
    }

public:

    AVLTree() {
        root = NULL;
    }

    void insert(int x) {
        root = insert(root, x);
    }

    bool search(int x) {
        return search(root, x) != NULL;
    }

    void display() {
        inorder(root);
        cout << endl;
    }
};

int main() {

    AVLTree avl;

    avl.insert(10);
    avl.insert(20);
    avl.insert(30);
    avl.insert(40);
    avl.insert(50);
    avl.insert(25);

    cout << "Inorder Traversal: ";
    avl.display();

    cout << "Search 25: "
         << (avl.search(25) ? "Found" : "Not Found")
         << endl;

    cout << "Search 100: "
         << (avl.search(100) ? "Found" : "Not Found")
         << endl;

    return 0;
}

**OUTPUT**
<img width="496" height="242" alt="image" src="https://github.com/user-attachments/assets/05888d38-f94c-485f-b1f5-ce9f3ef1089e" />
