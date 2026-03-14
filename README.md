# QA-DSA---34-LinkedlistCRUD

function Node(val){
    this.val=val;
    this.next =null
}

var MyLinkedList = function() {
    this.head=null;
    this.size=0
};

/** 
 * @param {number} index
 * @return {number}
 */
MyLinkedList.prototype.get = function(index) {
    if(index<0 || index >= this.size) return -1
    let currnode=this.head
    for(let i =0;i<index;i++){
        currnode=currnode.next
    }
    return currnode.val
};

/** 
 * @param {number} val
 * @return {void}
 */
MyLinkedList.prototype.addAtHead = function(val) {
    let newnode= new Node(val);
    newnode.next=this.head;
    this.head = newnode;
    this.size++
};

/** 
 * @param {number} val
 * @return {void}
 */
MyLinkedList.prototype.addAtTail = function(val) {
    let newnode= new Node(val)
    // if(index<0 || index >= this.size) return;
    if(!this.head){
        this.head=newnode;
    }else{
        let currnode=this.head;
        while(currnode.next !==null){
            currnode= currnode.next;
        }
        currnode.next=newnode
    }
    this.size++
};

/** 
 * @param {number} index 
 * @param {number} val
 * @return {void}
 */
MyLinkedList.prototype.addAtIndex = function(index, val) {
    let newnode = new Node(val)
    if(index<0 || index > this.size) return;
    if(index===0){
       return this.addAtHead(val)
    }

     if(index===this.size){
       return this.addAtTail(val)
    }
    let currnode=this.head

    for(let i=0;i<index-1;i++){
        currnode=currnode.next
    }
    newnode.next=currnode.next
    currnode.next = newnode
    this.size++
};

/** 
 * @param {number} index
 * @return {void}
 */
MyLinkedList.prototype.deleteAtIndex = function(index) {
     if(index<0 || index >= this.size) return;
    if(index===0){
        this.head=this.head.next
    }
    else{
     let currnode=this.head
     for(let i =0;i<index-1;i++){
        currnode=currnode.next
     }
   currnode.next=  currnode.next.next
}
     this.size--
};

/** 
 * Your MyLinkedList object will be instantiated and called as such:
 * var obj = new MyLinkedList()
 * var param_1 = obj.get(index)
 * obj.addAtHead(val)
 * obj.addAtTail(val)
 * obj.addAtIndex(index,val)
 * obj.deleteAtIndex(index)
 */
